# 02 — Storage

## Layout

Two tiers, chosen so that random-write database load and bulk sequential media load do not compete:

| Device | Size | Filesystem | Mount | Holds |
|---|---|---|---|---|
| NVMe p1 | 512 MB | vfat | `/boot/firmware` | Bootloader config, kernel, initramfs |
| NVMe p2 | ~235 GB | ext4 | `/` | OS, Docker images/volumes, Postgres + MariaDB data |
| USB disk p1 | ~916 GB | ext4 | `/media/bulk` | Photo originals, ownCloud user files |

Databases live on NVMe because Postgres and MariaDB are latency-sensitive and do heavy small random writes. Media lives on the cheap large USB disk because it is written once and read sequentially.

## fstab

```
proc                                        /proc           proc  defaults          0  0
PARTUUID=xxxxxxxx-01                        /boot/firmware  vfat  defaults          0  2
PARTUUID=xxxxxxxx-02                        /               ext4  defaults,noatime  0  1
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx   /media/bulk     ext4  noatime,nofail    0  1
```

Two mount options are doing real work here:

- **`noatime`** — stops the kernel writing an access timestamp on every file *read*. On a photo library being scanned by ML jobs, that removes a large volume of pointless writes. Straight win for SSD endurance.
- **`nofail`** — lets the system boot when the USB disk is absent or slow to enumerate. Without it, a disconnected USB disk drops you into an emergency shell on a headless machine, which means physical access to recover. **Always use `nofail` for removable media.**

Find the identifiers for your own disks with:

```bash
lsblk -o NAME,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINT
```

Prefer `UUID=`/`PARTUUID=` over `/dev/sda1`. USB device names are assigned in enumeration order and will shuffle.

## Naming your mount points honestly

Name a mount point after its *role*, not the hardware you thought was behind it:

```
/media/bulk        good — describes purpose
/media/nvme        bad if the device is actually a USB disk
```

This repo previously used `/media/nvme` for the **USB** disk. Everything worked, but every later audit had to re-derive which physical device was which, and it made "is the SSD full?" a confusing question to answer. Cheap mistake, annoying half-life.

## Swap: zram, not a swapfile

Raspberry Pi OS defaults to `dphys-swapfile` on disk. This host uses **zram** instead — a compressed block device in RAM:

```bash
sudo apt install zram-tools
```

```ini
# /etc/default/zramswap
ALGO=zstd
PERCENT=50
```

```bash
cat /proc/swaps       # should show /dev/zram0
```

Why: an on-disk swapfile turns memory pressure into sustained SSD writes, and swap is the single most write-amplifying workload you can put on flash. zram trades a little CPU for compression and touches the disk never. With 8 GB RAM and ~2.5 GB in use, swap is effectively never needed anyway — it exists as a safety valve.

## Verifying SSD health

Install `nvme-cli` on any NVMe-booting Pi. Without it the drive's own health log is unreadable, so you get no early warning of wear or flash failure.

```bash
sudo apt install nvme-cli
sudo nvme smart-log /dev/nvme0n1
```

The fields that matter:

| Field | Meaning | Healthy |
|---|---|---|
| `critical_warning` | Composite fault bitmask | `0` |
| `percentage_used` | Vendor estimate of rated endurance consumed | Low; >100% means past rated life |
| `available_spare` | Remaining reserve blocks | `100%`, threshold `10%` |
| `media_errors` | Uncorrectable read errors | **`0` — always** |
| `data_units_written` | Lifetime writes, in 512 KB units | Compare against the drive's rated TBW |
| `unsafe_shutdowns` | Power lost without a clean flush | Should stay flat |

Convert lifetime writes to TB:

```bash
# data_units_written × 512 KB
awk 'BEGIN { printf "%.2f TB\n", 2297160 * 512 * 1024 / 1e12 }'
```

### `unsafe_shutdowns` deserves attention

This counter is the one that predicts *data* loss rather than *device* wear. Every increment is a moment the filesystem and any running database lost power mid-write.

To find out whether your hardware reports it accurately, read the counter, do one deliberate clean reboot, and read it again:

```bash
sudo nvme smart-log /dev/nvme0n1 | grep -E 'power_cycles|unsafe_shutdowns'
sudo shutdown -r now
# after it comes back:
sudo nvme smart-log /dev/nvme0n1 | grep -E 'power_cycles|unsafe_shutdowns'
```

If `power_cycles` increments by 1 and `unsafe_shutdowns` stays flat, the counter is trustworthy — and any historical count represents **real** power loss. (Some Pi 5 + BGA-SSD combinations are reported to log false positives, so it is worth confirming on your own hardware rather than assuming either way.)

On this host the counter proved accurate, and the historical figure was high. The fix for real power loss is a UPS, not a filesystem tweak.

## Trim

`fstrim.timer` is enabled by default on Raspberry Pi OS and runs weekly. Confirm it:

```bash
systemctl status fstrim.timer
sudo fstrim -av
```

## Next

→ [03 — Docker stacks](03-docker-stacks.md)
