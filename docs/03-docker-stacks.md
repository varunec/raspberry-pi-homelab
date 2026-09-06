# 03 — Docker stacks

## Organising principle

Every service is a Compose stack in its own directory under `/opt/stacks/`:

```
/opt/stacks/
├── immich/      compose.yml + .env
├── owncloud/    compose.yaml + .env
├── pihole/      compose.yml
├── beszel/      docker-compose.yml
└── watchtower/  compose.yaml
```

Why `/opt/stacks` rather than a home directory:

- Survives user changes; not tied to one account's permissions
- `/opt` is the FHS location for self-contained add-on software
- One predictable path to back up, and one to `git init`

Each stack is managed independently:

```bash
cd /opt/stacks/immich
docker compose up -d
docker compose logs -f
docker compose pull && docker compose up -d   # update
```

## Immich — photo library

Four containers: API server, machine-learning service, Postgres (with pgvector for embeddings), and Valkey (Redis fork) for the job queue.

Key points from the Compose file:

- **Pin the Postgres image by digest.** Immich's database uses vector extensions; a surprise major-version bump will not start against an existing data directory. The upstream file pins by SHA256 for exactly this reason — keep it.
- **`POSTGRES_INITDB_ARGS: '--data-checksums'`** enables page checksums so silent corruption is detected rather than served.
- **Database on NVMe, originals on the bulk disk.** `DB_DATA_LOCATION` points at fast local storage; `UPLOAD_LOCATION` at the big disk. Immich's docs explicitly warn against putting the database on a network share.
- **`IMMICH_HOST=0.0.0.0`** on the ML service forces IPv4 binding — without it the server can fail to reach ML on some Docker network configurations.
- **Machine learning is CPU-only here.** The Pi 5 has no supported accelerator for Immich's ML; face and object recognition on a large import takes hours. It is a background job, so this is fine, but expect the first ingest to be slow and to keep all four cores busy.

## ownCloud — private cloud

Three containers: the ownCloud server, MariaDB, and Redis for file locking and caching.

- `MARIADB_AUTO_UPGRADE=1` runs `mysql_upgrade` automatically after an image bump.
- `--max-allowed-packet=128M` and `--innodb-log-file-size=64M` are tuned up from defaults for large file uploads.
- `OWNCLOUD_MYSQL_UTF8MB4=true` — required for full Unicode filenames (including emoji). Set it at install time; changing it later means a table conversion.
- Redis file locking is on. Without it, concurrent sync clients can corrupt each other's uploads.

> **Do not copy upstream's example passwords.** The upstream ownCloud example uses `owncloud` as the database username *and* password *and* database name. It is fine for a laptop demo and unacceptable on anything reachable. See [`SECURITY.md`](../SECURITY.md).

## Pi-hole — network DNS

Single container, binding host ports 53/tcp and 53/udp.

- `FTLCONF_dns_listeningMode: 'all'` is needed because Docker's bridge NAT makes queries appear to come from a non-local subnet, which Pi-hole would otherwise refuse.
- Set the Pi as the **DHCP-advertised DNS server on your router**, so every device uses it without per-device configuration.
- Because it holds port 53, a Pi-hole outage is a LAN-wide DNS outage. Configure a secondary resolver on the router, or accept that rebooting the Pi takes name resolution down for everyone. Plan reboots accordingly.

## Beszel — monitoring

Two containers: the hub (web UI) and an agent.

- The agent runs with `network_mode: host` so it can read real host interface and disk statistics rather than the container's namespaced view.
- It mounts `/var/run/docker.sock:ro` to enumerate containers.
- The agent authenticates to the hub with a token and an SSH public key — **both are credentials**, keep them out of version control.

## Watchtower — automatic updates

Watches running containers and pulls newer images automatically.

This is a genuine trade-off, not a free win:

- ✅ Security patches land without manual effort
- ❌ Combined with `:latest` tags, a breaking upstream release can be deployed while you sleep
- ❌ **Automatic updates without tested backups is the dangerous combination.** An unattended major version bump that migrates a database schema is not reversible by rolling the image back.

If you run it, pin the tags that matter (databases especially), and make it report what it did:

```yaml
services:
  watchtower:
    image: ghcr.io/nicholas-fedor/watchtower
    container_name: watchtower     # see the trap below — do not omit this
    restart: always
    env_file:
      # Holds WATCHTOWER_NOTIFICATION_URL, which contains the ntfy topic.
      # Kept out of compose.yaml because compose.yaml gets backed up.
      - /etc/watchtower.env
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      TZ: Asia/Kolkata
      WATCHTOWER_CLEANUP: "true"              # delete the superseded image
      WATCHTOWER_NOTIFICATION_REPORT: "true"  # report every session, not just failures
      WATCHTOWER_NOTIFICATIONS_LEVEL: info
```

Notifications go to ntfy through shoutrrr's generic driver, where a `@` prefix on a query parameter becomes an HTTP header:

```
generic+https://ntfy.sh/<topic>?contenttype=text/plain&@Title=Watchtower&@Tags=whale
```

`contenttype=text/plain` matters — the default is JSON, and ntfy would render the raw JSON envelope as the notification body.

### Trap: Watchtower orphans itself from Compose

**Watchtower updates itself by replacing its own container**, and the replacement is created by Watchtower rather than Compose. It therefore carries none of the `com.docker.compose.*` labels.

The consequence is quiet and lasting: `docker compose ps` reports nothing while Watchtower is plainly running, and `compose.yaml` stops having any effect. Edits to it appear to succeed and change nothing — what runs is whatever was passed at first launch. On this host that hid a missing `WATCHTOWER_CLEANUP` for months, until 93 dangling images had accumulated to 41.7 GB.

Check ownership rather than assuming it:

```bash
docker inspect watchtower --format '{{index .Config.Labels "com.docker.compose.project"}}'
```

Empty output means Compose is not managing it. Recover with `docker stop watchtower && docker rm watchtower`, then `docker compose up -d`. Pinning `container_name` keeps the name stable across the recreate, which matters if cAdvisor series or alert rules reference it.

`WATCHTOWER_CLEANUP` is worth setting on day one for the same reason: on a Pi booting from a modest NVMe, a stack this size accumulates tens of gigabytes of superseded layers well before anyone thinks to look.

One scheduling note: with no `WATCHTOWER_SCHEDULE`, the poll interval counts 24 h **from container start**, so recreating it moves the daily run time. Set a 6-field cron (`WATCHTOWER_SCHEDULE: "0 0 4 * * *"`) if you need it pinned to a specific hour.

## Portainer — container UI

Web management for the Docker host. Note that anything with access to `/var/run/docker.sock` has effective root on the host, so Portainer's login is a root-equivalent credential. Give it a strong unique password and do not expose it publicly.

## A note on `:latest`

Several stacks here use `:latest` or `:release`. It is convenient and it is how upstream documents them, but it means "whatever was pushed most recently", so two hosts built a month apart are not running the same software and a `docker compose pull` is not reproducible.

Pin what you cannot afford to have change under you — databases above all:

```yaml
image: mariadb:10.11              # good: minor series pinned
image: postgres@sha256:41eacbe…  # better: exact image
image: owncloud/server:latest     # convenient, not reproducible
```

## Next

→ [04 — Networking](04-networking.md)
