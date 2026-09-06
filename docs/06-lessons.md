# 06 — Lessons learned

Findings from auditing this build. Written down because the mistakes are more instructive than the parts that worked, and because most of them are the *default* on a stock install rather than anything exotic.

---

## What worked well

**Booting from NVMe.** The single biggest quality-of-life improvement over SD. SD cards on a database workload wear out and fail without warning; after substantial use this SSD reported **1% wear, 100% spare blocks, and zero media errors**. Different category of hardware.

**Cloudflare Tunnel over port forwarding.** No inbound firewall rule, no public IP in DNS, no certificate renewal, and it works behind CGNAT. Removes an entire class of exposure.

**Compose stacks in one predictable directory.** `/opt/stacks/<service>/` makes every service discoverable, independently manageable, and trivially backup-able.

**zram instead of a disk swapfile.** Swap is the most write-amplifying workload you can put on flash. Compressed RAM swap costs a little CPU and zero SSD endurance.

**`noatime` everywhere.** Removes a write for every file *read* — significant when ML jobs are scanning a photo library.

---

## What I got wrong

### Naming a mount point after the wrong device

`/media/nvme` was the mount point for the **USB** disk. Everything functioned, but every later diagnosis had to re-derive which physical device was which, and "is the SSD full?" became a question you could answer wrongly. Name mounts after their *role* (`/media/bulk`), never after hardware you assume is behind them.

### Trusting `/var/run/reboot-required`

It does not exist on Raspberry Pi OS — the package that creates it is not installed. The check silently returns "no" forever, including right after a kernel upgrade. Compare `uname -r` against the installed `linux-image` version instead. A check that can never fire is worse than no check, because it reads as reassurance.

### Letting updates accumulate

Over 400 packages had queued up, including a six-minor-version kernel jump. Applying them all at once turns routine patching into a single high-risk change with a large blast radius and no way to bisect a regression. `unattended-upgrades` was not installed; the `apt-daily` timers being enabled only *looked* like automation — without that package they download but never install.

### Assuming apt restarts what it upgrades

After upgrading `cloudflared`, the tunnel kept running the old binary — visible as `/proc/<pid>/exe → /usr/bin/cloudflared (deleted)`. The package replaced the file but did not restart the unit, so the "update" was not actually in effect. The same applies to glibc and OpenSSL, where long-running processes hold the old library mapped. Install `needrestart`, or reboot.

### Assuming apt covers the bootloader

The Pi 5's bootloader lives in SPI flash. Upgrading the `rpi-eeprom` package only ships a newer image to disk; flashing needs `rpi-eeprom-update -a` and a reboot. This EEPROM was **a year behind** on a system that otherwise reported itself fully updated — including missing NVMe boot reliability fixes, on a machine that boots from NVMe.

### Not noticing a repository had silently stopped updating

Debian 13 verifies signatures with `sqv`, which rejected the vendor's SHA-1-signed key after 2026-02-01. The failure surfaces as a **warning**, and apt continues using its cached index:

```
W: ... The repository is not updated and the previous index files will be used.
```

So `apt upgrade` kept reporting success while that repository delivered nothing new. Installing the vendor's rotated key immediately revealed a version **six months newer** than what was installed. Grep apt's output for `^W:` — do not just watch the exit code.

### Hardcoding credentials in Compose files

Passwords and API tokens sat in plaintext inside `compose.yml` files. That is a problem before any thought of publishing: those files get copied, backed up, and shared. Use `.env` (gitignored) or Docker secrets, and commit only `.env.example`.

Related: a stray `.env` had been copied between stacks, so one service's directory contained another service's admin credentials — unused, unnoticed, and still a live secret sitting in an unexpected place.

### Leaving a Samba share pointed at a path that did not exist

`smb.conf` defined a share at `/media/album`; the actual data was at `/media/nvme/album`. `testparm` validated it happily — it checks *syntax*, not whether directories exist. Verify each share's path resolves:

```bash
testparm -s | grep -A3 '^\['
ls -ld /media/bulk
```

The same share was also `guest ok = yes` with `read only = no` and `0777` masks: an unauthenticated, world-writable network share. Any compromised device on the LAN — an IoT gadget, a guest phone — could read, alter, or encrypt its contents.

### Running services I did not need

A stock Raspberry Pi OS install has a *desktop* posture, not a server one. Listening on this "headless" server were `wayvnc` (5900), `cups` (631), `exim4` (25), `iperf3` (5201), and `samba-ad-dc` — an Active Directory domain controller, on a home file server. Audit with `ss -tlnp` and disable what you cannot justify.

### No host firewall

`ufw` was not installed. NAT is not a firewall: it protects against unsolicited inbound traffic from the internet, and does nothing about lateral movement from a compromised device already on your LAN.

Also worth knowing: **Docker's published ports bypass ufw entirely**, because Docker writes its own iptables rules. Bind containers to a specific interface (`127.0.0.1:9090:8080`) rather than trusting the firewall to contain them.

### No backups

The most serious gap, and the least visible. Roughly 140 GB of irreplaceable photos and files, with **no backup job of any kind** — no cron entry, no systemd timer. Meanwhile Watchtower was configured to update containers automatically, so an upstream breaking change could migrate a database schema unattended, overnight, with no way back.

Automatic updates without tested backups is the genuinely dangerous combination. Either is defensible alone.

### Ignoring the power-loss counter

The SSD reported that a large majority of its power cycles were **unclean** — power lost without a flush. I initially assumed this was a known Pi 5 false-positive. Testing it settled the question: a deliberate clean reboot incremented `power_cycles` but left `unsafe_shutdowns` **unchanged**, proving the counter accurate and the history real.

Every one of those was a chance to corrupt Postgres or MariaDB mid-write. It had not caused visible damage yet — but "hasn't failed yet" is not a control. A UPS is the fix.

---

### The recurring shape: things that succeed while doing nothing

Building the monitoring stack surfaced the same failure mode five separate times. In every case a command reported success, a service came up healthy, and the intended effect did not happen:

| What I did | What reported | What actually happened |
|---|---|---|
| Set `Storage=persistent` in a `10-` journald drop-in | `systemctl restart` OK | Vendor's `40-rpi-volatile-storage.conf` sorts later and won — logs still in RAM |
| Guarded an edit with `grep -q host-gateway` on the whole file | "already present" | Matched a *different* service's entry; the intended service never got it |
| `D="$(grep -c X f \|\| echo 0)"` | script exits 0 | `grep -c` prints `0` **and** exits 1, so both zeros are captured → stray line → node_exporter discards the **entire** metrics file |
| Inferred repo health from index-file mtimes | 4 repos "broken" | Debian stable's index legitimately goes weeks unchanged — all four were fine |
| `mkdir -p /opt/…` in a script with `set -uo pipefail` (no `-e`) | script continues | `/opt` is root-owned; `mkdir` and `cd` both failed and the script wrote into `$HOME` |

The common thread is that **the check and the effect were never connected**. Each guard tested something adjacent to what mattered.

The habit that catches all five: after configuring something, verify the *outcome* rather than the *command's exit code*.

- Not "did `systemctl restart` succeed" but "does `/var/log/journal/<machine-id>/` now exist"
- Not "is Alertmanager healthy" but "did the message arrive on my phone"
- Not "did the script run" but `node_textfile_scrape_error == 0`

That last one is the general form: **prefer a signal produced by the system you are configuring over one produced by the tool doing the configuring.**

## The general lesson

Most of these are not exotic misconfigurations. They are **defaults** — a desktop-oriented OS image, upstream example passwords, a monitoring counter nobody reads, a reboot flag that silently never fires. The system ran fine throughout; nothing was visibly broken. Everything above was found by deliberately looking, not by something failing.

Which is the actual point: on a machine holding data you cannot replace, "it's working" and "it's healthy" are different claims, and only one of them can be verified.

---

## Priority order for fixing

If you are working through a similar list, roughly this order — by expected damage, not by effort:

1. **Backups.** Everything else is recoverable; data loss is not.
2. **Rotate credentials** that were hardcoded or shared, especially anything reachable through a tunnel.
3. **UPS**, if unclean shutdowns are real.
4. **Close unneeded listeners**; put admin UIs behind an identity check.
5. **`unattended-upgrades`** and `needrestart`, so patching stops being an event.
6. **Firewall**, with containers bound to specific interfaces.
7. **Pin image tags** for anything stateful.

## Remediation status

Tracked honestly, because a findings list with no follow-through is just a complaint.

| # | Item | Status |
|---|---|---|
| 1 | Backups — data (photos, files, databases) | ⚠️ Job built and its safety guards tested, but **no backup taken yet** — the destination disk lives unplugged |
| 1b | Backups — configuration | ✅ Snapshot repo, mirrored off-box, secrets age-encrypted ([09](09-git-secrets-and-config-backup.md)) |
| 2 | Database + Pi-hole credentials rotated to 32/28-char random values, moved to `.env` at mode `600` | ✅ Done |
| 2b | Beszel agent token and Cloudflare Tunnel token | ⚠️ Pending — both require rotation in their vendor dashboards |
| 2c | ownCloud web admin password | ⚠️ Pending — must be changed via the UI or `occ`, not env vars |
| 3 | UPS | ⚠️ 3S module fitted and powering the Pi; **I²C telemetry not yet wired**, so it still only *delays* a dirty shutdown ([11](11-power-and-data-backup.md)) |
| 4 | Unneeded listeners (`wayvnc`, `cups`, `exim4`, `iperf3`, `samba-ad-dc`) | ❌ Still enabled |
| 4b | Identity check in front of admin UIs | ❌ Not configured |
| 5 | `unattended-upgrades`, `needrestart` | ✅ Security-only auto-upgrades; `needrestart` in list-only mode; auto-reboot off (this host is the LAN's DNS) |
| 6 | Host firewall | ❌ `ufw` not installed |
| 7 | Image tag pinning | ⚠️ Partial — Immich's Postgres and Valkey pinned by digest; the rest track `latest` |
| 8 | Monitoring and alerting | ✅ Prometheus + Alertmanager + Grafana, 15 rules, 11 service probes, phone delivery verified against a real outage ([08](08-monitoring.md)) |
| 9 | Boot/shutdown event logging | ✅ Persistent journald, `wtmpdb`, power-event marker service |
| — | Kernel, userland, and boot EEPROM fully updated | ✅ Done |
| — | Broken Samba share path (`/media/album` did not exist) | ❌ Not yet corrected |
| — | `server_name` collision between two nginx vhosts | ✅ Resolved — dead vhost disabled, relative redirects enabled |
| — | Memory cgroup disabled, so container memory was unmeasurable | ✅ `cgroup_enable=memory` ([08](08-monitoring.md)) |
| — | Watchtower orphaned from Compose by its own self-updates; no image cleanup | ✅ Reclaimed under Compose with a pinned `container_name`; `WATCHTOWER_CLEANUP` on, 41.7 GB of dangling images pruned, session reports now sent to the phone |

### Three later lessons worth recording

**A service can be uid-sensitive in a way that looks like total failure.** ownCloud runs as uid 33 and chmods its data directory at startup. After a storage migration reset ownership to uid 1000, that chmod failed with EPERM and *every* request returned 503 — with the real cause buried in the application log, not the container log. The fix was chowning **two directories**, not the 95 GB beneath them. Worth checking ownership before assuming a database or upgrade problem.

**Give your monitoring `restart: always`, not `unless-stopped`.** After a clean reboot, Prometheus stayed down while everything else came back. Nothing reported it, because the thing that reports outages was the thing that was out. That is the one failure your monitoring can never tell you about — the proper fix is a dead-man's switch, an external service that alerts when your pings *stop*.

**A container can outlive the Compose file that describes it.** Watchtower updates *itself* by replacing its own container. The replacement is created by Watchtower, not by Compose, so it inherits none of the `com.docker.compose.*` labels. After nine self-updates, `docker compose ps` in the stack directory printed an empty table while a healthy Watchtower was plainly running — and `compose.yaml` had been inert for months. Editing it changed nothing; what actually ran was whatever had been passed at first launch.

That is how a missing `WATCHTOWER_CLEANUP` went unnoticed long enough to leave **93 dangling images and 41.7 GB** on the root filesystem, which fell from 39% to 18% once pruned.

Detection is one command:

```bash
docker inspect <name> --format '{{index .Config.Labels "com.docker.compose.project"}}'
```

Empty output means Compose does not own that container, whatever the directory layout implies. The fix is to remove it and `docker compose up -d`. Pin `container_name` while you are there, so the name stays stable for anything keying on it — cAdvisor series and alert rules both do.

It is the same shape as the five above: the file existed, every command succeeded, and the effect never happened. Worth running that inspect against any long-lived container you believe Compose manages.

### Rotating database credentials without breaking the app

Worth writing down, because the obvious approach silently fails. MariaDB's `MYSQL_ROOT_PASSWORD` and `MYSQL_PASSWORD` **only apply when the data directory is first initialised**. Editing them in `compose.yaml` and restarting does *not* change the password on an existing database — it just gives the application the wrong one.

The actual sequence:

```bash
# 1. Back up first — dump, don't copy the live data directory
docker exec owncloud_mariadb mariadb-dump -u root -p'OLD' \
  --all-databases --single-transaction --routines --events > backup.sql
docker cp owncloud_server:/mnt/data/config/config.php ./config.php.bak

# 2. Change the passwords inside the database
docker exec -i owncloud_mariadb mariadb -u root -p'OLD' <<'SQL'
ALTER USER 'owncloud'@'%'      IDENTIFIED BY 'NEW_APP_PASSWORD';
ALTER USER 'root'@'%'          IDENTIFIED BY 'NEW_ROOT_PASSWORD';
ALTER USER 'root'@'localhost'  IDENTIFIED BY 'NEW_ROOT_PASSWORD';
FLUSH PRIVILEGES;
SQL

# 3. Update the application's own stored copy (ownCloud caches it in config.php)
docker exec owncloud_server sh -c \
  "sed -i \"s|'dbpassword' => '.*'|'dbpassword' => 'NEW_APP_PASSWORD'|\" /mnt/data/config/config.php"

# 4. Move the values into .env, switch compose.yaml to ${VAR} references, then
docker compose up -d --force-recreate

# 5. Verify — both that the new credentials work and the old ones don't
curl -s http://localhost:9090/status.php     # installed:true, needsDbUpgrade:false
docker exec -u www-data owncloud_server occ user:list   # proves a real DB read
```

Generate alphanumeric-only passwords (`openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 32`). Special characters need escaping in PHP config, YAML, TOML, and shell simultaneously, and one of those layers will eventually get it wrong.

Also update the container healthcheck: a hardcoded `--password=<old-value>` in the healthcheck will fail the container even when the application itself is fine. Read it from the environment instead:

```yaml
test: ["CMD-SHELL", "mariadb-admin ping -u root --password=\"$$MYSQL_ROOT_PASSWORD\""]
```

(`$$` escapes the `$` so Compose passes it through to the container rather than interpolating it at parse time.)
