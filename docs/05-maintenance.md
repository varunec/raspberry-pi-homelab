# 05 — Maintenance runbook

Operational procedures, plus the traps that cost real time on this platform.

## Health check

One pass over everything that matters:

```bash
# Hardware
vcgencmd measure_temp        # idle ~47 °C on an active cooler
vcgencmd get_throttled       # 0x0 = never throttled this boot
uptime

# Capacity
df -h -x tmpfs -x devtmpfs
free -h

# Services
systemctl is-system-running
systemctl --failed
docker ps --format 'table {{.Names}}\t{{.Status}}'

# Storage health
sudo nvme smart-log /dev/nvme0n1 | grep -E \
  'critical_warning|percentage_used|available_spare|media_errors|unsafe_shutdowns'

# Errors since boot
journalctl -p err -b --no-pager | tail -30
sudo dmesg -T | grep -iE 'i/o error|ext4-fs error|read-only'
```

### Reading `get_throttled`

Returns a bitmask; `0x0` is what you want. Bits 0–3 are *currently* active, bits 16–19 mean it *happened since boot*:

| Bit | Meaning |
|---|---|
| 0 / 16 | Under-voltage |
| 1 / 17 | ARM frequency capped |
| 2 / 18 | Currently throttled |
| 3 / 19 | Soft temperature limit active |

Under-voltage on a Pi 5 almost always means an inadequate PSU. The Pi 5 wants **5 V / 5 A (27 W) USB-C PD**; with a smaller supply it boots but limits peripheral power.

---

## Trap 1: `/var/run/reboot-required` does not exist on Raspberry Pi OS

The standard Debian "do I need to reboot?" check is:

```bash
[ -f /var/run/reboot-required ] && echo YES
```

That file is created by the **`update-notifier-common`** package, which is **not installed** on Raspberry Pi OS. The check therefore returns "no" forever — including immediately after a kernel upgrade. It is not a false negative you can spot; it is a check that never fires.

Compare the running kernel against the installed one instead:

```bash
uname -r                                   # running
dpkg-query -W -f='${Version}\n' linux-image-rpi-2712   # installed
```

If they differ, reboot. Or install the package so the flag works:

```bash
sudo apt install update-notifier-common
```

---

## Trap 2: apt does not restart everything it upgrades

Some packages restart their service on upgrade; others only replace the binary on disk. `cloudflared` is in the second group — after `apt upgrade` the tunnel keeps running the **old** binary until something restarts it.

Detect processes running deleted binaries:

```bash
sudo ls -l /proc/$(pgrep -n cloudflared)/exe
# → /usr/bin/cloudflared (deleted)   ← stale, needs restart
```

Find every such process on the system:

```bash
sudo lsof +c 0 2>/dev/null | grep -w DEL | awk '{print $1, $2}' | sort -u
```

Or install `needrestart`, which checks this automatically after each apt run:

```bash
sudo apt install needrestart
sudo needrestart
```

The same class of problem applies to **glibc and OpenSSL upgrades**: long-running processes keep the old shared library mapped until restarted. A reboot resolves all of it at once.

---

## Trap 3: the EEPROM bootloader is not upgraded by apt

`apt upgrade` may bump the `rpi-eeprom` **package** — that only delivers a newer bootloader image to `/usr/lib/firmware/`. The SPI flash is untouched until you explicitly flash it.

```bash
sudo rpi-eeprom-update              # compare CURRENT vs LATEST
sudo rpi-eeprom-update -a && sudo reboot
```

You can go years behind on bootloader fixes — including NVMe boot reliability improvements — while believing the system is fully updated.

---

## Trap 4: apt signing keys expire and rotate

Debian 13 verifies repository signatures with **`sqv` (Sequoia)**, which enforces a stricter policy than the old `gpgv`. SHA-1 signatures were rejected outright from **2026-02-01**. Third-party repositories signing with legacy keys break, and the failure is a *warning*, not an error:

```
W: An error occurred during the signature verification.
   The repository is not updated and the previous index files will be used.
```

That wording matters. apt **keeps working** using its stale cached index, so upgrades appear to succeed while the repository silently stops delivering anything new. It can go unnoticed for months.

Fix by fetching the vendor's current key:

```bash
# Back up first
sudo cp -a /usr/share/keyrings/vendor.gpg /usr/share/keyrings/vendor.gpg.bak

curl -fsSL https://vendor.example/key.gpg | sudo tee /usr/share/keyrings/vendor.gpg >/dev/null
sudo apt update
```

Inspect a keyring to see what you actually have — key size, creation date, and whether it carries the signing subkey the repository is using:

```bash
gpg --show-keys /usr/share/keyrings/vendor.gpg
```

Read the error text: apt names the exact fingerprint it needs (`Missing key <FPR>, which is needed to verify signature`). Confirm the key you install carries that fingerprint.

**Check for this class of failure explicitly**, because it will not fail loudly:

```bash
sudo apt update 2>&1 | grep -E '^(W|E):'
```

---

## Routine update procedure

```bash
# 1. Refresh, and check nothing is silently failing
sudo apt update 2>&1 | grep -E '^(W|E):'

# 2. Preview — especially what would be REMOVED
sudo apt-get -s full-upgrade | grep -E '^(Remv|Inst)' | head -40

# 3. Apply, keeping existing config files
sudo DEBIAN_FRONTEND=noninteractive apt-get -y \
  -o Dpkg::Options::=--force-confdef \
  -o Dpkg::Options::=--force-confold \
  full-upgrade

# 4. Verify
sudo dpkg --audit
systemctl --failed
uname -r; dpkg-query -W -f='${Version}\n' linux-image-rpi-2712

# 5. Reboot if the kernel, glibc, systemd or firmware changed
sudo reboot
```

Always read step 2's `Remv` lines. Library soname transitions (`libfoo1` → `libfoo2`) are normal and safe; an unexpected removal of something you depend on is not.

After a reboot, confirm the stack came back:

```bash
systemctl --failed
docker ps --format 'table {{.Names}}\t{{.Status}}'
```

Docker restarts its containers automatically given `restart: always` or `unless-stopped` — verify rather than assume.

## Automatic security updates

Letting 400+ updates accumulate turns routine patching into a risky big-bang change. Enable unattended upgrades so security fixes land continuously:

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
sudo unattended-upgrade --dry-run --debug     # verify it works
```

> Note that `apt-daily.timer` and `apt-daily-upgrade.timer` being *enabled* does **not** mean updates install automatically — without `unattended-upgrades` they only refresh the package lists and download.

---

## Backups

Nothing above protects against deletion, corruption, or a failed database migration. RAID is not a backup; neither is a second directory on the same disk.

The minimum worth having — one nightly, offsite, verified:

```bash
sudo apt install restic
```

```bash
#!/usr/bin/env bash
# /usr/local/bin/backup.sh
set -euo pipefail
export RESTIC_REPOSITORY="..."       # object storage, remote host, etc.
export RESTIC_PASSWORD_FILE=/root/.restic-pass

# Dump databases to a consistent snapshot first — copying live DB files is not safe
docker exec immich_postgres pg_dumpall -U "$DB_USER" | zstd > /var/backups/immich.sql.zst
docker exec owncloud_mariadb mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" --all-databases | zstd > /var/backups/owncloud.sql.zst

restic backup /opt/stacks /var/backups /media/bulk/files
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
restic check          # verify repository integrity
```

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Nightly backup

[Timer]
OnCalendar=daily
Persistent=true       # run on next boot if the machine was off

[Install]
WantedBy=timers.target
```

**Copying a running database's data directory produces a corrupt backup.** Always dump, or stop the container first.

And test a restore. A backup you have never restored from is a hypothesis, not a backup.

---

## Power

Every unclean shutdown risks filesystem and database corruption. Track it:

```bash
sudo nvme smart-log /dev/nvme0n1 | grep -E 'power_cycles|unsafe_shutdowns'
```

If `unsafe_shutdowns` is a large fraction of `power_cycles`, the machine is genuinely losing power (see [02 — Storage](02-storage.md) for how to confirm the counter is accurate on your hardware). A small UPS eliminates the entire failure class, and is the highest-value hardware addition to a homelab that hosts databases.

## Next

→ [06 — Lessons](06-lessons.md)
