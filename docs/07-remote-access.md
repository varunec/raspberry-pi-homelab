# 07 — Remote access with Tailscale

How to reach the Pi over SSH from anywhere — a hotel, mobile data, another country — without port forwarding, without exposing SSH to the internet, and without a static IP.

This is written as a follow-along guide. Every step includes how to verify it worked, because the failure modes here are quiet: things look configured but don't actually work until you're 3,000 km away and can't fix them.

---

## The problem

A normal homelab SSH config looks like this:

```
Host rpi
    HostName 192.168.*.*
    User youruser
```

`192.168.*.*` is a private address. It only means anything inside your own house. The moment you leave, `ssh rpi` hangs and times out. Everything in this repo becomes unreachable.

## Why not just forward port 22?

You *can* forward port 22 on your router to the Pi. Don't.

An SSH port open to the internet gets scanned and brute-forced continuously — within hours of opening it, you'll see thousands of login attempts in `journalctl -u ssh`. Key-only authentication makes that survivable, but you're still betting your entire homelab on `sshd` having no exploitable bug, forever. It also needs a static IP or dynamic DNS, and doesn't work at all behind CGNAT (common on mobile and fibre ISPs).

## Options compared

| Approach | Terminal access | Setup | Exposes anything publicly? |
|---|---|---|---|
| **Tailscale** | ✅ Native `ssh` | ~10 min | No — encrypted mesh, no open ports |
| **Raspberry Pi Connect** | ⚠️ Browser shell only | Zero (preinstalled on Pi OS) | No — relayed by Raspberry Pi |
| **Cloudflare Tunnel + Access** | ✅ Native `ssh` via `ProxyCommand` | ~20 min | No — outbound tunnel |
| Port forwarding | ✅ Native `ssh` | ~5 min | **Yes — SSH open to the world** |

**Raspberry Pi Connect** is worth knowing about: it ships with Raspberry Pi OS, needs no setup beyond signing in, and gives you a shell in the browser at `connect.raspberrypi.com`. Excellent emergency fallback — but it's browser-only, so you can't use `scp`, `rsync`, or any local tooling through it.

**Cloudflare Tunnel** makes sense if you already run `cloudflared` for web services (this repo does — see [04 — Networking](04-networking.md)). It's more moving parts, and puts SSH behind Access policies.

**Tailscale** is the pragmatic choice for terminal access: a WireGuard-based mesh where your devices get stable `100.x.y.z` addresses and talk directly to each other, NAT traversal handled for you. The free tier covers a personal homelab comfortably.

Set up **both** Tailscale and Pi Connect. They fail independently, and the cost of a second option is zero.

---

## Prerequisites

- SSH already working on your **local network** (you'll need it for step 1 and for the host-key check in step 5)
- A Tailscale account — free, sign up with Google/GitHub/Microsoft at [tailscale.com](https://tailscale.com)
- Physical or local access to the Pi, in case something goes wrong

> Do this **while you're still on the same network as the Pi**. If a step fails, you want to be able to walk over to it.

---

## Step 1 — Install Tailscale on the Pi

```bash
ssh rpi
curl -fsSL https://tailscale.com/install.sh | sh
```

If you'd rather read before executing (reasonable — it runs as root):

```bash
curl -fsSL https://tailscale.com/install.sh -o /tmp/ts-install.sh
less /tmp/ts-install.sh
sudo sh /tmp/ts-install.sh
```

The script detects the distribution, adds Tailscale's apt repository and signing key, and installs the `tailscale` package.

**Verify:**

```bash
tailscale version                   # e.g. 1.98.9
systemctl is-enabled tailscaled     # enabled  <- survives reboot
systemctl is-active tailscaled      # active
```

`enabled` is the one that matters. If it says `disabled`, the daemon won't come back after a power cut and you'll be locked out remotely:

```bash
sudo systemctl enable --now tailscaled
```

## Step 2 — Authenticate the Pi

```bash
sudo tailscale up --accept-dns=false --hostname=rpi
```

Two flags, both deliberate:

**`--accept-dns=false`** — by default Tailscale takes over the machine's DNS resolver to provide MagicDNS. On a host running **Pi-hole**, that rewrites `/etc/resolv.conf` and can break DNS for your whole network. Declining it keeps your resolver configuration exactly as it was.

**`--hostname=rpi`** — sets a predictable name in the admin console instead of whatever the machine reports.

### Why not `--ssh`?

Tailscale has a built-in SSH server (`tailscale up --ssh`) that authenticates by tailnet identity instead of SSH keys. It's genuinely nice, but the **default tailnet policy uses `"action": "check"`**, which forces periodic re-authentication *through a web browser*.

That silently breaks non-interactive use — scripts, `scp`, automation, cron, and any AI/agent tooling driving SSH for you. Since you already have working SSH keys, plain Tailscale networking underneath your existing `sshd` is simpler and never prompts.

### Completing the login

The command prints a URL:

```
To authenticate, visit:

    https://login.tailscale.com/a/xxxxxxxxxxxx
```

Open it in a browser and sign in. If you're running headless over SSH, just copy the URL to whatever machine has a browser.

**Verify:**

```bash
tailscale status
tailscale ip -4        # your Pi's tailnet address, e.g. 100.78.x.x
```

Before login this reports `Logged out` / `NeedsLogin`. After, you'll see your node listed.

## Step 3 — Install Tailscale on your client machine

**Windows:**

```powershell
winget install --id tailscale.tailscale
```

**macOS:** `brew install --cask tailscale` (or the Mac App Store version)

**Linux:** same install script as the Pi.

**Android / iOS:** the official app — genuinely useful, it lets you SSH from a phone in a pinch.

Sign in with the **same account** you used for the Pi. Devices only see each other if they're on the same tailnet.

**Verify — from the client, not the Pi:**

```bash
tailscale status
```

You should see both machines. The line for the Pi tells you a lot:

```
100.78.x.x   rpi   you@   linux   active; direct 192.168.*.*:41641, tx 3916 rx 3820
```

`direct` means a peer-to-peer connection. If it says `relay "xyz"`, traffic is going through a Tailscale DERP relay — still encrypted and still works, just slower. Common behind strict NAT.

```bash
tailscale ping 100.78.x.x
```

```
pong from rpi (100.78.x.x) via 192.168.*.*:41641 in 2ms
```

## Step 4 — Verify SSH reaches the Pi over the tailnet

Before touching config files, confirm the port is actually reachable:

```bash
nc -vz 100.78.x.x 22          # Linux/macOS
```

```powershell
Test-NetConnection -ComputerName 100.78.x.x -Port 22    # Windows
```

You want `succeeded` / `TcpTestSucceeded : True`.

## Step 5 — Add an SSH config entry (and handle the host key properly)

Your first connection to the tailnet address will fail:

```
Host key verification failed.
```

This is **correct behaviour**, not a bug. SSH stores host keys per hostname. `100.78.x.x` is a name it has never seen, so it refuses rather than risk connecting to an impostor.

The lazy fix is `StrictHostKeyChecking=accept-new`, which trusts whatever answers. Don't — it defeats the protection at exactly the moment it matters.

**Do this instead.** First, read the Pi's real host key fingerprint over your *already-trusted* LAN connection:

```bash
ssh rpi 'ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub'
# 256 SHA256:dTLVXcLIWzmpASSf...  root@rpi (ED25519)
```

Then tell SSH that the tailnet alias is the *same host* you already trust, with `HostKeyAlias`:

```
# ~/.ssh/config

# Home LAN only - fails once you leave the house
Host rpi
    HostName 192.168.*.*
    User youruser
    IdentityFile ~/.ssh/id_ed25519

# Works from anywhere via Tailscale
Host rpi-ts
    HostName 100.78.x.x
    HostKeyAlias rpi
    User youruser
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30
    ServerAliveCountMax 4
```

`HostKeyAlias rpi` makes SSH verify the tailnet connection against the `rpi` entry already in `known_hosts`. You get:

- No second host-key entry to maintain
- The tailnet connection cryptographically pinned to the key you verified on the LAN
- A **genuine** key mismatch still fails loudly

`ServerAliveInterval 30` sends a keepalive every 30 seconds so sessions survive the NAT timeouts and flaky wifi you'll meet on the road.

Keep **both** aliases. If `tailscaled` ever misbehaves, plain `ssh rpi` still works at home — don't make Tailscale a single point of failure on your own network.

## Step 6 — Verify the traffic really goes over the tailnet

```bash
ssh rpi-ts 'echo OK; hostname; echo $SSH_CONNECTION'
```

```
OK
rpi
100.94.x.x 61644 100.78.x.x 22
```

`$SSH_CONNECTION` is the proof. It shows `<client-ip> <client-port> <server-ip> <server-port>` **as the server sees it**. Both addresses in `100.x` range means the connection genuinely traversed the tailnet.

If you see `192.168.x.x` there, you connected over the LAN and have proved nothing about remote access.

## Step 7 — Disable key expiry for the Pi

**Do not skip this.** Tailscale node keys expire (default 180 days). When the Pi's key lapses it drops off the tailnet, and since the fix requires interactive browser login *on that machine*, you are locked out remotely — the exact scenario this whole setup exists to prevent.

Check the expiry date:

```bash
tailscale status --json | grep -i keyexpiry
```

Then in the [admin console](https://login.tailscale.com/admin/machines) → **Machines** → your Pi → **⋯** → **Disable key expiry**.

Do this for any always-on server. Leave it enabled for laptops and phones, where rotation is healthy.

## Step 8 — Test from a foreign network

Everything above was verified with both devices on the same LAN. That proves the tailnet works; it does **not** prove NAT traversal from outside.

Before you actually need it:

1. Turn wifi **off** on your phone so it's on mobile data
2. Tether your laptop to it
3. Run `ssh rpi-ts 'uptime'`

Five minutes now, versus discovering a problem when you have no way to fix it.

---

## Gotchas

### `ssh-keyscan` fails from Windows

Windows' bundled OpenSSH client is older than what recent Debian ships. Against a Pi running OpenSSH 10.x you'll see:

```
choose_kex: unsupported KEX method sntrup761x25519-sha512@openssh.com
```

The Pi offers a post-quantum key exchange that Windows' `ssh-keyscan` can't negotiate. `ssh` itself connects fine — only `ssh-keyscan` is affected. The `HostKeyAlias` approach in step 5 sidesteps this entirely, which is another reason to prefer it.

### Tailscale hijacking DNS

If you forget `--accept-dns=false` on a Pi-hole host, Tailscale rewrites `/etc/resolv.conf` and DNS can break network-wide. Fix without re-running the whole command:

```bash
sudo tailscale set --accept-dns=false
```

### `tailscaled` not enabled at boot

The install script enables it, but verify (step 1). A daemon that doesn't start after a power cut is indistinguishable from a dead Pi when you're abroad.

### Connections dropping on hotel wifi

That's what `ServerAliveInterval` is for. If it's still bad, add `mosh` — it survives roaming and suspend far better than SSH:

```bash
sudo apt install mosh
mosh --ssh="ssh -o HostKeyAlias=rpi" youruser@100.78.x.x
```

### It says `relay` instead of `direct`

Traffic is going through a DERP relay because NAT traversal failed. It works, just with more latency. Usually fixable by enabling UPnP/NAT-PMP on your router. Not worth chasing for terminal use.

---

## Troubleshooting

| Symptom | Check |
|---|---|
| `ssh rpi-ts` hangs | `tailscale status` on **both** ends — is each signed in and active? |
| `Host key verification failed` | Is `HostKeyAlias rpi` present, and does `rpi` exist in `known_hosts`? |
| `NeedsLogin` on the Pi | Auth URL expired. Re-run `sudo tailscale up --accept-dns=false` |
| Devices can't see each other | Different tailnets — confirm both signed in to the *same* account |
| Worked before, dead now | Node key expired (step 7), or the Pi is genuinely offline |
| DNS broken after install | `sudo tailscale set --accept-dns=false` |

Useful diagnostics:

```bash
tailscale netcheck          # NAT type, DERP latency
tailscale status --json     # full state
sudo journalctl -u tailscaled -n 50
```

---

## Removing it

```bash
sudo tailscale down                  # disconnect, keep installed
sudo tailscale logout                # forget credentials
sudo apt remove --purge tailscale    # remove entirely
```

Also delete the node from the admin console, or it lingers as an offline machine.

---

## What this does and doesn't give you

**Does:** encrypted access from any network; no open ports; no static IP or dynamic DNS; works behind CGNAT; stable addresses that don't change; the same access for `scp`, `rsync`, and local tooling.

**Doesn't:** monitor anything. Remote access is not remote *awareness*. If the Pi loses power or the SSD dies, Tailscale gives you no warning and no way in — the machine is simply gone. Pair it with uptime monitoring, and read [06 — Lessons](06-lessons.md) on why backups and a UPS matter more than access does.

Remote access lets you fix what's fixable. It doesn't make anything unbreakable.
