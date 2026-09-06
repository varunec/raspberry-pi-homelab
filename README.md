# Raspberry Pi 5 Homelab

A self-hosted photo library, private cloud, network-wide ad blocking, and monitoring stack running on a single Raspberry Pi 5 — reachable from anywhere without opening a port on my router.

This repository documents how it is built, why each choice was made, and the operational lessons learned running it.

> **Note on scope:** this repo documents *method and architecture*. Live values (passwords, tokens, domain, exact port map) are deliberately genericised — see [`SECURITY.md`](SECURITY.md).

---

## What it does

| Capability | Stack | Why |
|---|---|---|
| Photo & video library with ML search | [Immich](https://immich.app) | Self-hosted Google Photos replacement, with face/object recognition running locally |
| Private file cloud | [ownCloud](https://owncloud.com) | File sync and share, MariaDB + Redis backed |
| Network-wide DNS ad blocking | [Pi-hole](https://pi-hole.net) | Single DNS resolver for every device on the LAN |
| Container management UI | [Portainer](https://portainer.io) | Web UI for the Docker host |
| Automatic container updates | [Watchtower](https://github.com/nicholas-fedor/watchtower) | Keeps images current without manual pulls |
| Host & container metrics | [Beszel](https://beszel.dev) | Lightweight dashboard; agent reports to a hub |
| Remote access without port forwarding | Cloudflare Tunnel (`cloudflared`) | Outbound-only tunnel, no inbound firewall holes |
| SSH from anywhere | [Tailscale](https://tailscale.com) | WireGuard mesh — see [the step-by-step guide](docs/07-remote-access.md) |
| Self-hosted git | [Gitea](https://gitea.io) | Private repos on the LAN/tailnet, secrets encrypted before they land |
| Metrics & alerting | Prometheus · Alertmanager · Grafana · cAdvisor | Alerts to a phone via ntfy — see [08](docs/08-monitoring.md) |
| Media library | [Jellyfin](https://jellyfin.org) + \*arr management layer | Direct-play only on a Pi 5 — see [10](docs/10-media-stack.md) |
| Power protection | 3S Li-ion UPS module | 5V/5A, I²C telemetry — see [11](docs/11-power-and-data-backup.md) |
| LAN file share | Samba | Simple SMB share for local devices |
| Reverse proxy | nginx | Hostname-based routing to container ports |

---

## Architecture

```mermaid
graph TB
    subgraph internet["Internet"]
        user["Remote client"]
        cf["Cloudflare Edge"]
    end

    subgraph lan["Home LAN"]
        client["LAN devices"]
        router["Router / DHCP"]
    end

    subgraph pi["Raspberry Pi 5 (8GB) — Debian 13"]
        tunnel["cloudflared<br/>outbound tunnel"]
        nginx["nginx<br/>reverse proxy :80"]

        subgraph docker["Docker Engine"]
            immich["Immich<br/>server · ML · Postgres · Valkey"]
            oc["ownCloud<br/>server · MariaDB · Redis"]
            hole["Pi-hole<br/>DNS :53"]
            port["Portainer"]
            watch["Watchtower"]
            bes["Beszel + agent"]
        end

        smb["Samba (SMB share)"]
    end

    subgraph storage["Storage"]
        nvme["256GB NVMe<br/>OS + databases"]
        usb["1TB USB disk<br/>photos + files"]
    end

    user --> cf
    cf -.->|"outbound-only<br/>QUIC tunnel"| tunnel
    tunnel --> nginx
    client --> nginx
    client -->|"DNS"| hole
    router -->|"DNS server"| hole
    client --> smb

    nginx --> immich
    nginx --> oc
    nginx --> port
    nginx --> bes

    immich --> nvme
    oc --> nvme
    immich --> usb
    smb --> usb
    watch -.->|"docker.sock"| docker
```

**The key design decision:** nothing is port-forwarded. Cloudflare Tunnel makes an *outbound* connection from the Pi to Cloudflare's edge, and traffic flows back down that established tunnel. The router has no inbound rules, so there is no listening port on the public IP to attack.

---

## Hardware

| Component | Spec |
|---|---|
| Board | Raspberry Pi 5 Model B Rev 1.1, 8 GB RAM |
| SoC | Broadcom BCM2712 (quad-core Cortex-A76 @ 2.4 GHz), `aarch64` |
| Boot storage | 256 GB NVMe SSD via PCIe HAT (Samsung PM991a class) |
| Bulk storage | 1 TB USB 3.0 external disk, ext4 |
| Network | Gigabit Ethernet (Wi-Fi disabled) |
| Cooling | Active cooler — idles ~47 °C, no thermal throttling observed |

### PCIe Gen 3

The NVMe runs at PCIe Gen 3 rather than the default Gen 2:

```ini
# /boot/firmware/config.txt
dtparam=pciex1
dtparam=pciex1_gen=3
```

Gen 3 is **not officially certified** by Raspberry Pi on the Pi 5 — Gen 2 is the supported default. It roughly doubles theoretical NVMe bandwidth and works reliably on this board, but it is an at-your-own-risk setting. If you see NVMe dropouts or boot failures, remove the `pciex1_gen=3` line first.

---

## Software

| Layer | Version / detail |
|---|---|
| OS | Debian 13 "trixie", 64-bit (Raspberry Pi OS) |
| Kernel | 6.18.x (`rpt-rpi-2712`) |
| Container runtime | Docker Engine CE + containerd, Compose v2 plugin |
| Init | systemd |
| Swap | zram (compressed RAM swap, ~4 GB) — no disk swapfile, to spare SSD writes |

---

## Repository layout

```
.
├── README.md               ← you are here
├── SECURITY.md             ← what was redacted, and what to rotate
├── docs/
│   ├── 01-initial-setup.md ← OS install, NVMe boot, SSH hardening
│   ├── 02-storage.md       ← partitioning, fstab, mount strategy
│   ├── 03-docker-stacks.md ← every stack explained
│   ├── 04-networking.md    ← DNS, reverse proxy, Cloudflare Tunnel
│   ├── 05-maintenance.md   ← the runbook: updates, reboots, firmware
│   ├── 06-lessons.md       ← honest findings and things I got wrong
│   ├── 07-remote-access.md ← SSH from anywhere via Tailscale (standalone guide)
│   ├── 08-monitoring.md    ← Prometheus/Grafana/alerting, built alerts-first
│   ├── 09-git-secrets-and-config-backup.md  ← Gitea, SOPS+age, config snapshots
│   ├── 10-media-stack.md   ← Jellyfin + *arr, hardlinks, Pi 5 transcode limits
│   └── 11-power-and-data-backup.md  ← UPS wiring, restic, backup guards
├── stacks/                 ← sanitised Compose files
│   ├── immich/
│   ├── owncloud/
│   ├── pihole/
│   ├── beszel/
│   └── watchtower/
└── .gitignore
```

---

## Quick reference

Service ports on the LAN (all behind the reverse proxy externally):

| Service | Port |
|---|---|
| Immich | 2283 |
| ownCloud | 9090 |
| Pi-hole admin | 8080 |
| Pi-hole DNS | 53 (tcp/udp) |
| Portainer | 8000 / 9443 |
| Beszel | 8090 |
| Gitea | 3000 (SSH 2222) |
| Jellyfin | 8096 |
| Grafana | 3001 |
| Prometheus | 9091 |
| Alertmanager | 9093 |
| cAdvisor | 8081 |
| blackbox_exporter | 9115 |
| nginx | 80 |

The `*arr` services and download client are LAN/VPN only and deliberately
absent from any public route — see [10 — Media stack](docs/10-media-stack.md).

---

## Current status

Everything below is verified rather than aspirational:

- 26 containers running, all defined healthchecks passing
- 0 failed systemd units
- 11 HTTP service probes, all up; alerts delivered to a phone and verified end to end
- NVMe at **1% wear**, 100% spare blocks, 0 media errors
- Idle temperature ~47 °C, no throttling since boot
- Root filesystem 18% used; bulk disk 20% used
- Host fully patched — kernel, userland and boot EEPROM all current

See [`docs/06-lessons.md`](docs/06-lessons.md) for the problems found while auditing this — including the ones still open.

---

## License

Documentation released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — full text in [`LICENSE`](LICENSE).

Compose files under [`stacks/`](stacks/) are adapted from each project's upstream examples and retain their original licenses. See [`NOTICE`](NOTICE) for attribution and the no-warranty statement.
