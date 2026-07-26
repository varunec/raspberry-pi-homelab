# Documentation index

| # | Document | Covers |
|---|---|---|
| 01 | [Initial setup](01-initial-setup.md) | OS install, NVMe boot, EEPROM, SSH hardening, Docker install |
| 02 | [Storage](02-storage.md) | Two-tier layout, fstab, zram, SSD health monitoring |
| 03 | [Docker stacks](03-docker-stacks.md) | Every service explained, with the trade-offs |
| 04 | [Networking](04-networking.md) | Cloudflare Tunnel, nginx, Pi-hole DNS, Samba, firewall |
| 05 | [Maintenance](05-maintenance.md) | Health checks, update runbook, four platform traps, backups |
| 06 | [Lessons](06-lessons.md) | What worked, what I got wrong, priority order for fixes |

Plus [`SECURITY.md`](../SECURITY.md) — what was redacted and how to handle secrets.

## Suggested reading order

If you are **building something similar**: 01 → 02 → 03 → 04, then 05 before you go live.

If you are **here from a CV or portfolio link**: [06 — Lessons](06-lessons.md) is the most interesting, and the [architecture diagram](../README.md#architecture) gives the shape in one screen.

If you are **debugging a Raspberry Pi that says it is up to date but isn't**: [05 — Maintenance](05-maintenance.md), the four "Trap" sections.
