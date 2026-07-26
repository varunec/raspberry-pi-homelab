# 04 — Networking

## Overview

```
Remote client ──HTTPS──▶ Cloudflare edge
                              │
                    outbound QUIC tunnel
                              │
                              ▼
                    cloudflared (on the Pi)
                              │
                              ▼
                    nginx :80  ──▶ container ports
LAN client ───────────────────┘
```

No inbound port is open on the router. This is the single most valuable property of the whole design.

## Cloudflare Tunnel

`cloudflared` dials **out** to Cloudflare's edge and keeps a persistent QUIC connection open. Requests to your hostname arrive at Cloudflare and are pushed back down that existing connection. Consequences:

- **No port forwarding**, so nothing to find on your public IP
- **Works behind CGNAT**, where port forwarding is impossible anyway
- **Your home IP is not published** in DNS
- TLS terminates at Cloudflare's edge, so no certificate management on the Pi

Install and run:

```bash
# Cloudflare's apt repository — note the signing key rotates (see docs/05-maintenance.md)
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main" \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list

sudo apt update && sudo apt install cloudflared
```

Create the tunnel in the Cloudflare Zero Trust dashboard, then install the service. **Put the token in a root-only environment file, not on the command line** — see [`SECURITY.md`](../SECURITY.md) for why and how.

Verify the tunnel is healthy:

```bash
systemctl status cloudflared
sudo journalctl -u cloudflared -n 30
```

A healthy start logs precheck results for DNS resolution, UDP/QUIC connectivity, TCP connectivity and Cloudflare API reachability, then selects `quic` as the primary protocol.

### Put an identity check in front of admin UIs

A tunnel makes a service reachable from the whole internet — it is *not* an access control. Portainer, the Pi-hole admin page and Beszel should sit behind a **Cloudflare Access** policy (email OTP or an identity provider) so authentication happens at the edge, before a request ever reaches the Pi. Only genuinely public services should be open.

## nginx reverse proxy

nginx maps hostnames to local container ports:

```nginx
# /etc/nginx/sites-available/example.com
server {
    listen 80;
    server_name example.com www.example.com;

    client_max_body_size 10G;      # large file uploads

    location / {
        proxy_pass http://localhost:9090;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;   # WebSocket support
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 3600s;   # long uploads / sync sessions
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo nginx -t          # always test before reloading
sudo systemctl reload nginx
```

`client_max_body_size` is the one people hit first — nginx defaults to 1 MB and will reject larger uploads with a 413 long before the application sees them.

nginx listens on port 80 only, because TLS is terminated at Cloudflare's edge. If you also want direct LAN access over HTTPS, add a certificate locally — but do not assume the tunnel gives you encryption *inside* the LAN.

## DNS with Pi-hole

Pi-hole is the LAN's resolver. Point your router's DHCP at it so every device inherits it automatically.

Because it owns port 53:

- Rebooting the Pi takes DNS down for the whole network
- If it fails and no secondary is configured, the LAN loses name resolution entirely

Configure a secondary DNS on the router as a fallback, or be deliberate about when you reboot.

## Samba share

An SMB share for LAN devices:

```ini
# /etc/samba/smb.conf
[bulk]
   path = /media/bulk
   browseable = yes
   read only = no
   valid users = youruser
   create mask = 0664
   directory mask = 0775
```

```bash
sudo smbpasswd -a youruser     # Samba keeps its own password database
sudo systemctl restart smbd
testparm -s                    # validate config, and show the effective values
```

Two things worth getting right:

- **Do not use `guest ok = yes` with `read only = no`.** That is an unauthenticated, writable share — anyone on the LAN (including a compromised IoT device) can read, alter, or encrypt the contents. Use `valid users`.
- **Do not use `create mask = 0777`.** World-writable files are rarely what you want; `0664`/`0775` is the sane default.

Check that the path in `smb.conf` actually exists. `testparm` validates *syntax*, not whether the directory is there — a share pointing at a nonexistent path is accepted at config level and simply fails at connect time:

```bash
testparm -s | grep -A3 '^\['      # list shares and paths
ls -ld /media/bulk                # confirm each path resolves
```

## Firewall

A host firewall is worth having even behind NAT, because it limits what a compromised LAN device can reach.

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
# Narrow 192.168.0.0/16 to your actual subnet (e.g. 192.168.1.0/24) if you know it
sudo ufw allow from 192.168.0.0/16 to any port 22    proto tcp   # SSH, LAN only
sudo ufw allow from 192.168.0.0/16 to any port 53                # DNS, LAN only
sudo ufw allow from 192.168.0.0/16 to any port 445   proto tcp   # SMB, LAN only
sudo ufw enable
sudo ufw status verbose
```

> **Docker bypasses ufw.** Docker writes its own iptables/nftables rules, so a published container port (`ports:` in Compose) is reachable even when ufw claims to deny it. To keep a container LAN-only, bind it explicitly to an interface instead of relying on the firewall:
>
> ```yaml
> ports:
>   - "192.168.*.*:8080:80"     # LAN interface only (use your real address)
>   - "127.0.0.1:9090:8080"     # localhost only — reverse proxy reaches it, nothing else does
> ```
>
> Any service that is only ever accessed through nginx or the tunnel should bind to `127.0.0.1`.

## Audit what is actually listening

Do this periodically — services get enabled by default and quietly stay that way.

```bash
sudo ss -tlnp                        # TCP listeners with owning process
sudo ss -ulnp                        # UDP
```

Then ask, for each line, *does this need to be reachable, and from where?* Common surprises on a stock Raspberry Pi OS install: `wayvnc` (5900), `cups` (631), `exim4` (25), `iperf3` (5201), and `samba-ad-dc` — none of which a headless server usually needs.

```bash
sudo systemctl disable --now wayvnc.service cups.service iperf3.service
sudo systemctl disable --now samba-ad-dc.service      # unless you truly run a domain controller
```

## Next

→ [05 — Maintenance](05-maintenance.md)
