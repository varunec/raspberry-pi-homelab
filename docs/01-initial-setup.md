# 01 — Initial setup

## Goal

A headless Raspberry Pi 5 booting from NVMe, reachable over SSH with keys only, ready to host Docker workloads.

## 1. Flash the OS

Raspberry Pi OS (64-bit, Debian 13 "trixie" base) written with Raspberry Pi Imager.

Use Imager's **advanced options** (gear icon) before writing — it pre-seeds first-boot config so the Pi never needs a monitor or keyboard:

- Set hostname
- Enable SSH, **public-key only** (paste your `~/.ssh/id_ed25519.pub`)
- Set username and a strong password
- Set locale and timezone

This writes a `firstrun.sh` and `userconf.txt` to the boot partition. It is far less error-prone than editing those files by hand.

## 2. Boot from NVMe

The Pi 5 has a PCIe lane exposed via the FPC connector; an M.2 HAT adapts it to an NVMe SSD.

First boot from SD card, then confirm the kernel sees the drive:

```bash
lsblk
sudo nvme list          # requires: sudo apt install nvme-cli
```

Enable PCIe and set the boot order to try NVMe first:

```bash
sudo raspi-config
# Advanced Options → Boot Order → NVMe/USB Boot
```

Then in `/boot/firmware/config.txt`:

```ini
# Enable the external PCIe lane
dtparam=pciex1

# Optional: run the lane at Gen 3 instead of the default Gen 2.
# NOT officially supported on the Pi 5 — remove this line first if
# you see NVMe dropouts or boot failures.
dtparam=pciex1_gen=3
```

Clone the SD card to the NVMe (Raspberry Pi OS ships `piclone` as **Accessories → SD Card Copier**), shut down, remove the SD card, boot.

Verify you are actually running from NVMe:

```bash
findmnt /              # source should be /dev/nvme0n1p2
```

## 3. Update the bootloader EEPROM

The Pi 5 keeps its bootloader in SPI flash, **separate from the OS**. Upgrading the `rpi-eeprom` apt package only delivers a newer bootloader *file* — it does not flash it. This is easy to miss and matters for NVMe boot reliability, which saw fixes across 2025–2026.

```bash
sudo rpi-eeprom-update            # shows CURRENT vs LATEST
sudo rpi-eeprom-update -a         # stage and flash
sudo reboot
sudo rpi-eeprom-update            # should now report "up to date"
```

Do not interrupt power during the flash. If it fails, Raspberry Pi Imager can write a bootloader **rescue SD image** that restores the factory bootloader — but that needs physical access, so pick a moment when you can reach the machine.

## 4. Basic hardening

```bash
# Confirm key-only SSH
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh

# Keep the machine patched automatically (see docs/05-maintenance.md for why)
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

Add a host alias on your workstation so you can just type `ssh rpi`:

```
# ~/.ssh/config
Host rpi
    HostName 192.168.*.*          # replace with your Pi's LAN address
    User youruser
    IdentityFile ~/.ssh/id_ed25519
```

## 5. Enable hardware interfaces you actually need

Only what you use — every enabled interface is extra attack surface and extra boot time.

```ini
# /boot/firmware/config.txt
dtparam=i2c_arm=on
```

## 6. Install Docker

Use Docker's official convenience script or apt repository — **not** the Debian `docker.io` package, which lags well behind.

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER"
newgrp docker                     # or log out and back in
docker run --rm hello-world
```

> Adding your user to the `docker` group is equivalent to granting passwordless root: any member can bind-mount `/` into a privileged container. That is an accepted trade-off on a single-admin host, but it is not a sandbox.

## Next

→ [02 — Storage](02-storage.md)
