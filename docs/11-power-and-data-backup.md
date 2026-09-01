# 11 — Power protection and data backup

The two things that actually threaten data on a homelab: losing power mid-write, and losing the disk. Neither is solved by monitoring — monitoring only tells you it happened.

---

## Part 1 — Power

### Measure before you buy

The SSD's own SMART log tells you whether you have a problem:

```bash
sudo nvme smart-log /dev/nvme0n1 | grep -E 'power_cycles|unsafe_shutdowns'
```

On this host the ratio was stark: **315 unclean out of 376 power cycles** — roughly 84%. Every one of those was a moment the filesystem and any running database lost power mid-write.

**Confirm the counter is trustworthy before acting on it.** Some Pi and SSD combinations are reported to log false positives. Test it: read the counter, do one deliberate clean reboot, read it again.

```
before:  power_cycles 375   unsafe_shutdowns 315
after:   power_cycles 376   unsafe_shutdowns 315
```

`power_cycles` incremented, `unsafe_shutdowns` did not. The counter is accurate, and the history therefore represents real power loss.

### Choosing a module

For a Pi 5 the requirement is **5V at 5A** (27W). Below that the Pi boots but caps total USB peripheral current at 600 mA — which matters if you have bus-powered storage attached.

A standalone module is often a better fit than a HAT: HATs contend for the GPIO stack, which may already be occupied by an M.2 adapter or a display.

### Read the port labels very carefully

On a 3S module (three cells in series):

| Port | Direction | Voltage | Connect to |
|---|---|---|---|
| **Type-C male** | output | **5V** | the Pi's USB-C input |
| **DC5521 female** | **input** | **12.6V 2A** | the charger |
| **XH2.54 male** | output | **12.6V** | **nothing on a Pi** |
| Switch | — | — | output on/off |

> **The XH2.54 is 12.6V out, not 5V.** It looks exactly like something that should plug in somewhere. Connecting it to a Pi destroys the Pi. Leave it unplugged and insulated.

A 5V USB supply **cannot** charge a 3S pack — it needs 12.6V. The Pi's own 27W brick is the wrong voltage and the wrong connector.

### First power-up

1. **Check the battery LEDs before applying any charger.** On these modules a lit LED means that cell is inserted backwards.
2. **If there is no output, press the BOOT button on the PCB** — the protection chip often needs waking on first use. A dead-seeming module is normal, not a fault.
3. **Measure the 5V output with a multimeter** before it touches the Pi. Thirty seconds against the cost of the board and everything on it.

### A UPS alone does not fix unclean shutdowns

This is the part people miss. Without a data connection, a power cut means: the Pi keeps running, the battery drains, the Pi drops dead. That is still an unclean shutdown — just delayed by a couple of hours.

Converting it into a *clean* one requires the Pi to **know** mains has failed. These modules expose an **INA219** current/voltage sensor over I²C.

| Signal | Reliability | Use for |
|---|---|---|
| Current **sign** | excellent | detecting mains loss — negative means discharging |
| **Voltage** | excellent near empty | the shutdown threshold |
| Percentage | rough | display only |

Vendor demos typically compute percentage as a linear voltage map — for a 3S pack, something like `(voltage - 9) / 3.6 * 100`. Lithium discharge curves are **flat through the middle**, so a mid-range percentage is a guess. But the curve drops **steeply near empty**, which is exactly where the threshold sits — so trigger on **voltage**, not on the derived percentage.

Wire **GND, SDA, SCL only**. Do **not** connect the module's 5V pin: that would power the Pi through the GPIO header, bypassing its input protection. Power stays on the Type-C.

I²C is a shared bus, so this coexists with an existing display — a common OLED sits at `0x3c`, the INA219 at `0x40`–`0x43`. Only SDA and SCL need doubling up; ground can take any of the other free ground pins.

---

## Part 2 — Data backup

### Back up less than you think

Measure first, then exclude aggressively:

| Category | Back up? |
|---|---|
| Photo originals | ✅ irreplaceable |
| Documents and files | ✅ irreplaceable |
| Databases | ✅ small, and highest value per byte |
| Films, TV, music | ❌ entertainment, re-obtainable |
| Thumbnails, transcodes | ❌ regenerated from originals |
| Downloads, sessions, logs | ❌ transient |

On this host that turned ~151 GB on disk into ~139 GB worth backing up — and roughly 1 GB of that is databases.

**The databases matter more than their size suggests.** Without them you restore loose files but lose albums, faces, tags, shares and all metadata.

### Dump databases, never copy their files

```bash
docker exec <db> mariadb-dump -u root --single-transaction --routines --events --all-databases
docker exec <db> pg_dumpall -U "$USER"
```

Copying a live database's data directory produces a **corrupt** backup that looks fine until you try to restore it. And a failed dump should **abort the whole run** rather than produce a snapshot containing a broken database.

### The guard that matters most

```bash
mountpoint -q "$MOUNT_POINT" || die "not a mountpoint - refusing to write"
```

Writing to an unmounted mount point is the classic way to fill your **root** filesystem with a "backup" sitting on the same disk as the data it is meant to protect. Check it twice — before your own mount attempt and after.

Test it with the disk absent. It should abort and write nothing:

```
ABORT: backup disk is not attached - plug it in and re-run
exit=1
root filesystem: unchanged
```

### Verify, and expose freshness

```bash
restic check --read-data-subset=2%
```

A backup that has never been verified is a hypothesis.

Then write a timestamp somewhere your monitoring reads:

```bash
date +%s > /var/lib/node_exporter/backup-timestamp
```

```yaml
- alert: BackupStale
  expr: (time() - backup_last_success_timestamp_seconds) / 86400 > 30
```

This is the piece that stops a backup rotting unnoticed. On this host a manual copy sat **four months** out of date without anyone noticing, because nothing was watching it.

### The password is a single point of failure

Losing the repository password makes the backup permanently unreadable — the same trap as an encryption key stored inside the thing it decrypts.

Store it outside the machine: in the encrypted secrets bundle that leaves the host, in a password manager, or printed. Then verify you can actually restore using only what you kept.

---

## The honest summary

A UPS without a data connection delays a crash. Monitoring without backups tells you precisely what you lost. Backups you have never restored from are untested assumptions.

Each of the three is only worth having when it is finished — and "finished" is further along than it feels.
