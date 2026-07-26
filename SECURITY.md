# Security notes for this repository

## What has been removed from these files

Every file in this repo has been sanitised. The following categories of value were present in the live configuration and have been replaced with placeholders:

| Category | Placeholder used |
|---|---|
| Database passwords | `${DB_PASSWORD}` / `changeme` |
| Application admin passwords | `${ADMIN_PASSWORD}` |
| Pi-hole web/API password | `${PIHOLE_PASSWORD}` |
| Beszel agent token and public key | `${BESZEL_TOKEN}` / `${BESZEL_KEY}` |
| Cloudflare Tunnel token | never in a file — see below |
| Public domain name | `example.com` |
| Drive serial numbers | removed |
| Real LAN addressing | generic RFC1918 examples |

## If you are forking or adapting this

Generate your own secrets. Do not reuse anything that looks like a credential in this repo — everything here is a placeholder, and any value that resembles a real one should be treated as already compromised.

```bash
# Generate a strong random password
openssl rand -base64 32
```

## Handling the Cloudflare Tunnel token

The tunnel token is a bearer credential: anyone holding it can run your tunnel. It must **never** appear in a Compose file, a shell history, or a systemd unit's `ExecStart`, because full command lines are world-readable via `ps` and `/proc/<pid>/cmdline` to every local user on the machine.

Store it in a root-owned environment file instead:

```bash
sudo install -o root -g root -m 600 /dev/null /etc/cloudflared/tunnel.env
echo 'TUNNEL_TOKEN=your-token-here' | sudo tee /etc/cloudflared/tunnel.env >/dev/null
```

```ini
# /etc/systemd/system/cloudflared.service.d/override.conf
[Service]
EnvironmentFile=/etc/cloudflared/tunnel.env
ExecStart=
ExecStart=/usr/bin/cloudflared --no-autoupdate tunnel run --token ${TUNNEL_TOKEN}
```

Verify the token is no longer visible:

```bash
ps -o cmd -C cloudflared    # should not contain the token
```

## Pre-publish checklist

Run these before every push. They catch the mistakes that matter.

```bash
# 1. Any file that looks like real secrets
grep -rniE '(password|passwd|token|secret|api[_-]?key)\s*[:=]' . \
  --exclude-dir=.git --exclude=SECURITY.md

# 2. Committed .env files (should return nothing)
git ls-files | grep -E '(^|/)\.env$'

# 3. Your real domain
grep -rn 'yourdomain\.tld\|your-real-domain' . --exclude-dir=.git

# 4. Private keys, certs, tunnel credentials
git ls-files | grep -iE '\.(pem|key|crt|p12|pfx)$|credentials\.json'

# 5. JWT-shaped strings (Cloudflare tunnel tokens look like this)
grep -rnoE 'eyJ[A-Za-z0-9_-]{20,}' . --exclude-dir=.git
```

If you have *already* pushed a secret, rotating it is the only real fix. Deleting the file does not help — the object stays in the repository history and in any fork or clone.

## Publishing your own homelab: think about what you disclose

A homelab repo is a genuinely good portfolio piece, but a live inventory of an internet-reachable system is also a reconnaissance document. Consider not publishing:

- **Exact software versions.** They tell a reader precisely which CVEs apply on the day they read it.
- **Your public hostname alongside your service map.** Either is fine alone; together they are a target list.
- **Your full open-port map**, if the host has no firewall.
- **Anything that ties the host to your physical location** (SSIDs, regulatory domain, timezone plus ISP).

Documenting *how* you built something carries all the portfolio value. Documenting *what is currently listening on which port at which hostname* mostly carries the risk.
