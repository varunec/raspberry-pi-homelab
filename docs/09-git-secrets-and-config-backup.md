# 09 — Self-hosted git, encrypted secrets, and config backup

Gitea on the Pi, secrets encrypted with SOPS + age before they ever reach it, and a configuration snapshot that can rebuild the machine.

---

## The circular-dependency trap

Two ideas sound sensible and are quietly broken:

**"I'll store my credentials in my self-hosted git, so switching laptops is easy."**
Git stores plaintext, forever. Anything committed is readable by anyone who can clone, and stays in history after deletion. "Self-hosted" describes *where* the data lives, not whether it is protected.

**"I'll back the Pi up to Gitea, so I can restore it if it dies."**
Gitea runs *on* the Pi. If the SSD fails, the backup dies with it. This is version control, not backup.

Both fail the same way: **the thing protecting you lives inside the thing it protects you from.** The same trap catches your encryption key — you cannot store the decryption key inside the repository it decrypts.

So the rules are:

1. Encrypt secrets **before** they enter git.
2. Keep the decryption key **outside** every repo, backed up independently.
3. Mirror repos **off the machine** they describe.

---

## Gitea

```yaml
services:
  gitea:
    image: gitea/gitea:1
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=sqlite3
      - GITEA__server__ROOT_URL=${GITEA_ROOT_URL}
      - GITEA__server__SSH_PORT=2222
      - GITEA__security__INSTALL_LOCK=true
      - GITEA__service__DISABLE_REGISTRATION=true
      - GITEA__service__REQUIRE_SIGNIN_VIEW=true
      - GITEA__repository__DEFAULT_PRIVATE=private
    ports:
      - "3000:3000"
      - "2222:22"       # host sshd owns 22
```

SQLite is the upstream recommendation for a single user: one file to back up, no second container.

**`INSTALL_LOCK=true` matters most.** Gitea's web setup wizard creates an admin account with no authentication. Leaving it reachable is the single biggest risk when standing up a new instance. Locking it means creating the admin from the CLI instead:

```bash
docker exec -u git gitea gitea admin user create \
  --admin --username you --email you@example.com --password "$PW"
```

### Two failures worth knowing about

**Port 22 collision inside the container.** The non-rootless `gitea/gitea` image already runs its own OpenSSH daemon on port 22. Setting `START_SSH_SERVER=true` starts Gitea's built-in Go SSH server as well, and they fight:

```
[E] Unable to GetListener: listen tcp :22: bind: address already in use
```

`START_SSH_SERVER=true` is for the `-rootless` image variant only.

**Removing the variable does not fix it.** Gitea persists settings to `/data/gitea/conf/app.ini` on first run, and its env-to-ini mapping only ever *sets* keys — it never removes them. The old value stays. You must explicitly override:

```yaml
- GITEA__server__START_SSH_SERVER=false
```

This "config persisted on first run" behaviour applies to every `GITEA__*` variable. Check what actually took effect:

```bash
grep -A20 '^\[server\]' /opt/stacks/gitea/data/gitea/conf/app.ini
```

**The image has `wget`, not `curl`** — a curl-based healthcheck fails permanently and the container never reports healthy:

```yaml
test: ["CMD-SHELL", "wget -q -O /dev/null http://localhost:3000/api/healthz || exit 1"]
```

### Reaching it privately

Expose Gitea to the LAN and your tailnet only — no public route. Combined with [07 — Remote access](07-remote-access.md), that is reachable from anywhere without being reachable by everyone.

Set `ROOT_URL` to the address you actually use (the tailnet IP works at home and while travelling), or clone URLs and redirects come out wrong.

---

## Encrypting secrets with SOPS + age

[SOPS](https://github.com/getsops/sops) encrypts **values** while leaving keys and structure readable, so encrypted files still diff usefully. [age](https://github.com/FiloSottile/age) is the modern, simple key format.

```bash
age-keygen -o ~/.config/sops/age/keys.txt     # %APPDATA%\sops\age\keys.txt on Windows
```

The **public** key is safe to commit — it can only encrypt.

```yaml
# .sops.yaml
creation_rules:
  - path_regex: ^secrets[\\/].*
    age: age1...your-public-key...
  - path_regex: (^|[\\/])\.env(\..*)?$
    age: age1...your-public-key...
```

> **Use `[\\/]`, not `/`.** SOPS matches `path_regex` against the path **exactly as typed on the command line**. A rule written `^secrets/` silently fails to match `secrets\file.yaml` on Windows, and you get `no matching creation rules found` — which reads like a config error rather than a path-separator problem.

```bash
sops --encrypt --in-place secrets/example.yaml
sops secrets/example.yaml      # edit: decrypts, re-encrypts on save
```

What lands in git:

```yaml
homelab:
    gitea_admin: ENC[AES256_GCM,data:LOMMuQ0iQ9XTHw==,iv:...,type:str]
```

Check before every commit — ciphertext only:

```bash
git diff --cached
```

### The key is the whole system

The age private key is **not** in the repo and cannot be. Lose it and every secret is permanently unrecoverable — no reset, no recovery email. That is the intended security property, and it is also the way you lock yourself out.

Back it up somewhere independent: a password manager, a printed copy (it is ~180 bytes), an encrypted USB kept elsewhere. Then **verify by decrypting on a different machine** before relying on it.

Adding a second recipient is cheap insurance:

```bash
# add the second public key to .sops.yaml, then
sops updatekeys secrets/example.yaml
```

### Encrypting where you cannot decrypt

A useful property: the **public key alone** is enough to encrypt. Install `age` on the server, give it only the public key, and it can write encrypted backups it cannot itself read. A compromised server leaks ciphertext.

```bash
tar -czf - -C "$SECRETS" . | age -r "$AGE_PUBLIC_KEY" -o secrets.tar.gz.age
```

---

## Configuration snapshot

A script collects what is needed to rebuild the machine, committed on every run:

```
system/     system-info.md, fstab, boot config.txt + cmdline.txt, smb.conf, sshd_config
docker/     container / image / volume inventory
stacks/     compose files (values come from .env - encrypted)
nginx/      sites-available, snippets, conf.d, enabled listing
packages/   apt-mark showmanual, dpkg selections, apt sources
systemd/    enabled units, timers
secrets.tar.gz.age    age-encrypted: every .env, credentials, tunnel token,
                      SSH host keys, Samba password db
```

Restoring the **SSH host keys** is a small touch worth having: without them, every client reports a changed host key after a rebuild.

### A leak tripwire that checks lines, not filenames

Refuse to trust the snapshot if a credential appears in plaintext:

```bash
grep -rIn --exclude='*.age' --exclude-dir=.git \
     -e 'PASSWORD=' -e 'password:' -e 'TOKEN=' . \
  | grep -v -e '\${' -e 'passwd chat'
```

Two refinements learned the hard way:

- Match on **lines**, not filenames. A filename-based check flags every compose file containing `PASSWORD=${DB_PASSWORD}` — a variable reference, not a secret.
- Whitelist known false positives. Samba's `passwd chat` directive in `smb.conf` literally contains the string `password:` as a prompt pattern.

A tripwire that cries wolf gets ignored, which is worse than not having one.

### Scripts that write to `/opt` need care

```bash
sudo mkdir -p "$REPO" && sudo chown "$(id -u):$(id -g)" "$REPO"
cd "$REPO" || { echo "FATAL: cannot cd to $REPO" >&2; exit 1; }
[ "$PWD" = "$REPO" ] || exit 1
```

`/opt` is root-owned, so an unprivileged `mkdir -p` fails. With `set -uo pipefail` but **no `-e`**, the subsequent `cd` also fails and the script cheerfully continues **in whatever directory it started in**, scattering files across `$HOME`. Either use `set -e`, or check `cd` explicitly — and assert `$PWD` afterwards.

---

## Mirroring off the machine

A single `git push` can go to two places:

```bash
git remote set-url --push origin ssh://git@<pi>:2222/you/repo.git
git remote set-url --add --push origin git@github.com:you/repo.git
```

> The first `set-url --push` **replaces** the implicit default. Set the primary explicitly first, or pushes will go *only* to the newly added remote.

Authenticate the server to GitHub with a **deploy key** scoped to one repository, rather than an account-wide token:

```bash
gh repo deploy-key add rpi.pub --repo you/config-backup --allow-write
```

A compromised Pi then reaches exactly one repo.

Everything sensitive is already encrypted, so a private GitHub mirror stores ciphertext only — verify rather than assume:

```bash
gh api repos/you/repo/contents/secrets.tar.gz.age --jq .content \
  | base64 -d | head -c 40      # expect: age-encryption.org/v1
```

### `--force-with-lease` does not work with dual push URLs

The lease compares against the **remote-tracking ref**, which follows only your `fetch` remote. It knows nothing about the second push target and rejects with `stale info`. Push to that remote explicitly when you genuinely need to force:

```bash
git push --force git@github.com:you/repo.git main
```

Only reasonable on a single-writer repository where you are amending a commit you just made.

---

## What this covers, and what it does not

**Covers:** rebuilding the machine, and surviving the loss of the Pi, the laptop, or both.

**Does not cover:** the data. Photos, files, databases and Gitea's own repositories are not in here — they need a real backup. A configuration snapshot rebuilds the *system* in an hour or two; the data is simply gone.

See [06 — Lessons](06-lessons.md).
