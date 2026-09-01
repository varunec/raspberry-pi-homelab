# Documentation index

| # | Document | Covers |
|---|---|---|
| 01 | [Initial setup](01-initial-setup.md) | OS install, NVMe boot, EEPROM, SSH hardening, Docker install |
| 02 | [Storage](02-storage.md) | Two-tier layout, fstab, zram, SSD health monitoring |
| 03 | [Docker stacks](03-docker-stacks.md) | Every service explained, with the trade-offs |
| 04 | [Networking](04-networking.md) | Cloudflare Tunnel, nginx, Pi-hole DNS, Samba, firewall |
| 05 | [Maintenance](05-maintenance.md) | Health checks, update runbook, four platform traps, backups |
| 06 | [Lessons](06-lessons.md) | What worked, what I got wrong, priority order for fixes |
| 07 | [Remote access](07-remote-access.md) | Reaching the Pi over SSH from anywhere, with Tailscale |
| 08 | [Monitoring and alerting](08-monitoring.md) | Prometheus, Alertmanager, ntfy, Grafana, cAdvisor — alerts before dashboards |
| 09 | [Git, secrets, config backup](09-git-secrets-and-config-backup.md) | Gitea, SOPS + age encryption, config snapshots, off-box mirrors |
| 10 | [Media stack](10-media-stack.md) | Jellyfin and the \*arr layer — hardlinks, Pi 5 transcoding limits, naming |
| 11 | [Power and data backup](11-power-and-data-backup.md) | UPS selection and wiring, restic, the guards that matter |

Plus [`SECURITY.md`](../SECURITY.md) — what was redacted and how to handle secrets.

## Suggested reading order

If you are **building something similar**: 01 → 02 → 03 → 04, then 05 before you go live.

If you just want **remote SSH access to a Raspberry Pi**: [07 — Remote access](07-remote-access.md) is self-contained. It doesn't assume anything else in this repo, so you can follow it against any Pi or Linux box.

If you are **setting up monitoring**: read the first section of [08](08-monitoring.md) before installing anything. The order you build it in matters more than the tools you pick.

If you are **running media services on a Pi 5**: [10 — Media stack](10-media-stack.md) opens with the hardware limit that shapes every other decision.

If you are **here from a CV or portfolio link**: [06 — Lessons](06-lessons.md) is the most interesting, and the [architecture diagram](../README.md#architecture) gives the shape in one screen.

If you are **debugging a Raspberry Pi that says it is up to date but isn't**: [05 — Maintenance](05-maintenance.md), the four "Trap" sections.
