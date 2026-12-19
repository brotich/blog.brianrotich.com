---
layout: post
title: Fixing Ubuntu Boot After a Failed do-release-upgrade
date: 2026-12-19
description: Recovering an Ubuntu system after a failed do-release-upgrade leaves it dropping to an emergency shell or an initramfs prompt.
tags:
  - ubuntu
  - linux
  - boot
---

## Symptom → Cause Quick Reference

| Symptom | Cause | Fix |
|---|---|---|
| Emergency shell; `Key was rejected by service`; `FAT-fs (nvme0n1p1): IO charset iso8859-1 not found`; `boot-efi.mount` failed; `Dependency failed for local-fs.target` | `/boot` partition has an old kernel while `/lib/modules` has a new build/signing key; `nls_iso8859-1` module won't load | Steps 3–7: sync matching kernels onto `/boot`, rebuild initrd, update GRUB |
| Busybox `(initramfs)` shell; no LUKS passphrase prompt; root device not found | Initrd contains a 0-byte `/cryptroot/crypttab` because chroot `update-initramfs` ran while LUKS mapping name differed from `/etc/crypttab` | Step 6: rename mapping to `dm_crypt-0` (or open with that name), rebuild initrd, verify non-empty crypttab |
| GRUB `grub>` prompt | GRUB config couldn't load; often a side effect of regenerating/installing GRUB in a broken chroot state | Steps 5–7: ensure `/boot/grub/grub.cfg` exists and points to an existing kernel; reinstall GRUB with ESP mounted |

Use this runbook when an Ubuntu upgrade completed (or was interrupted) in a chroot/live environment and the installed system no longer boots.

It covers two related failures:

1. **Emergency shell after GRUB** — module signature errors and `/boot/efi` failing to mount because the kernel on `/boot` doesn't match the modules on the root filesystem.
2. **Busybox `(initramfs)` shell with no LUKS passphrase prompt** — the initrd was rebuilt while the LUKS mapping name didn't match `/etc/crypttab`, producing an empty `/cryptroot/crypttab`.

> **Warning:** Back up the `/boot` partition before modifying it. Use placeholders below and substitute your actual devices.

## Placeholders

```text
ESP_DEV     EFI System Partition, e.g. /dev/nvme0n1p1
BOOT_DEV    /boot partition, e.g. /dev/nvme0n1p2
LUKS_DEV    LUKS partition, e.g. /dev/nvme0n1p3
ROOT_LV     LVM root volume, e.g. /dev/mapper/ubuntu--vg-ubuntu--lv
KERNEL      Installed target kernel, e.g. 7.0.0-48-generic
PREV_KERNEL Optional fallback kernel, e.g. 7.0.0-44-generic
```

---

## Step 1 — Boot a live USB and inspect the disks

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
sudo blkid
```

Identify:

- the EFI System Partition (`vfat`)
- the `/boot` partition (`ext4`)
- the LUKS partition (`crypto_LUKS`)
- any LVM volumes after unlocking

Check UEFI/Secure Boot status:

```bash
[ -d /sys/firmware/efi ] && echo "UEFI boot"
cat /proc/cmdline
```

## Step 2 — Unlock LUKS using the crypttab target name

Use the name expected by the installed `/etc/crypttab` — normally `dm_crypt-0`. If you use an auto-generated name like `luks-<uuid>`, rebuilding the initrd later will produce a broken/empty crypttab (see Step 6).

```bash
sudo cryptsetup open LUKS_DEV dm_crypt-0
sudo vgchange -ay
sudo lvs
```

If the installed system does not use LUKS, skip `cryptsetup` and just activate LVM.

## Step 3 — Mount the installed root and inspect the damage

```bash
sudo mkdir -p /mnt/root
sudo mount ROOT_LV /mnt/root
```

Before mounting `/boot`, inspect the root filesystem’s own `/boot` directory:

```bash
sudo ls -lah /mnt/root/boot
```

If the upgrade ran without `/boot` mounted, this is where the newer kernels/initrds were written while the real `/boot` partition stayed stale.

Also inspect:

```bash
sudo cat /mnt/root/etc/crypttab
sudo cat /mnt/root/etc/fstab
sudo ls /mnt/root/boot
```

Check which kernel packages are installed:

```bash
sudo dpkg-query --admindir=/mnt/root/var/lib/dpkg \
  -W -f '${Package} ${Version} ${Status}\n' 'linux-image-*-generic' \
  | grep 'install ok installed'
```

Stage the correct kernel files from the rootfs `/boot`:

```bash
sudo mkdir -p /tmp/stage-boot
for k in KERNEL PREV_KERNEL; do
  for f in vmlinuz-$k initrd.img-$k config-$k System.map-$k; do
    [ -f /mnt/root/boot/$f ] && sudo cp -a /mnt/root/boot/$f /tmp/stage-boot/
  done
done
ls -lah /tmp/stage-boot
```

## Step 4 — Back up the `/boot` partition

```bash
sudo mkdir -p /mnt/bootpart
sudo mount -o ro BOOT_DEV /mnt/bootpart
sudo tar czf /tmp/boot-partition-backup.tar.gz -C /mnt/bootpart .
sudo umount /mnt/bootpart
ls -lh /tmp/boot-partition-backup.tar.gz
```

## Step 5 — Repair `/boot`

Clear the shadowed duplicate files from the root filesystem’s `/boot` (they are hidden once the real partition is mounted):

```bash
sudo find /mnt/root/boot -mindepth 1 -maxdepth 1 -exec rm -rf {} +
```

Mount the real `/boot` and ESP:

```bash
sudo mount BOOT_DEV /mnt/root/boot
sudo mount ESP_DEV /mnt/root/boot/efi
```

Remove stale/mismatched kernel files on the partition. Replace versions as appropriate:

```bash
sudo rm -f /mnt/root/boot/{System.map,config,vmlinuz,initrd.img}-6.17.0-19-generic
sudo rm -f /mnt/root/boot/{System.map,config,vmlinuz,initrd.img}-7.0.0-31-generic
sudo rm -f /mnt/root/boot/{System.map,config,vmlinuz,initrd.img}-7.0.0-44-generic
```

Copy in the matching 26.04 files and fix symlinks:

```bash
sudo cp -a /tmp/stage-boot/. /mnt/root/boot/

sudo ln -sfn vmlinuz-KERNEL             /mnt/root/boot/vmlinuz
sudo ln -sfn initrd.img-KERNEL          /mnt/root/boot/initrd.img
sudo ln -sfn vmlinuz-PREV_KERNEL        /mnt/root/boot/vmlinuz.old
sudo ln -sfn initrd.img-PREV_KERNEL     /mnt/root/boot/initrd.img.old

ls -lah /mnt/root/boot
```

**Rule:** every kernel version on `/boot` must match the modules/signing key in `/lib/modules/<kernel>` on the root filesystem.

## Step 6 — Enter the chroot and rebuild initrds

Bind-mount necessary filesystems:

```bash
for d in dev dev/pts proc sys run; do
  sudo mount --bind /$d /mnt/root/$d
done
[ -d /sys/firmware/efi/efivars ] && \
  sudo mount --bind /sys/firmware/efi/efivars /mnt/root/sys/firmware/efi/efivars
```

### Critical check: LUKS mapping name

Inside the chroot, the cryptsetup initramfs hook traces `/proc/mounts` and `/sys/dev/block` from the **live session**. If the active LUKS mapping is named `luks-<uuid>` but `/etc/crypttab` expects `dm_crypt-0`, the hook drops the entry and generates an **empty** `/cryptroot/crypttab`.

Option A: unlock with the correct name from Step 2.

Option B: if already unlocked under the wrong name, with root/boot unmounted:

```bash
sudo vgchange -an ubuntu-vg
sudo dmsetup ls
sudo dmsetup rename luks-<uuid> dm_crypt-0
sudo vgchange -ay ubuntu-vg
```

Then remount root, `/boot`, ESP, and bind mounts.

### Rebuild initrds

```bash
sudo chroot /mnt/root /usr/bin/env \
  PATH=/usr/sbin:/usr/bin:/sbin:/bin \
  DEBIAN_FRONTEND=noninteractive update-initramfs -c -k KERNEL

# Optional fallback kernel
sudo chroot /mnt/root /usr/bin/env \
  PATH=/usr/sbin:/usr/bin:/sbin:/bin \
  DEBIAN_FRONTEND=noninteractive update-initramfs -c -k PREV_KERNEL
```

There must be **no** warning like:

```text
cryptsetup: WARNING: target 'luks-...' not found in /etc/crypttab
```

### Verify the initrd contents

```bash
sudo unmkinitramfs /mnt/root/boot/initrd.img-KERNEL /tmp/initrd-check
file /tmp/initrd-check/cryptroot/crypttab
cat /tmp/initrd-check/cryptroot/crypttab
```

It must contain a non-empty entry, e.g.:

```text
dm_crypt-0 UUID=<luks-uuid> none luks
```

Also verify required modules/binaries exist:

```bash
sudo lsinitramfs /mnt/root/boot/initrd.img-KERNEL \
  | grep -E 'cryptsetup|dm-crypt|nvme|/lvm$|nls_iso8859-1'
```

## Step 7 — Regenerate GRUB and reinstall the bootloader

```bash
sudo chroot /mnt/root /usr/bin/env \
  PATH=/usr/sbin:/usr/bin:/sbin:/bin update-grub

sudo chroot /mnt/root /usr/bin/env \
  PATH=/usr/sbin:/usr/bin:/sbin:/bin \
  grub-install --target=x86_64-efi \
    --efi-directory=/boot/efi \
    --bootloader-id=ubuntu --recheck

sudo chroot /mnt/root /usr/bin/env \
  PATH=/usr/sbin:/usr/bin:/sbin:/bin \
  grub-editenv /boot/grub/grubenv unset recordfail
```

Verify the default entry points at `KERNEL`:

```bash
grep -E "^(menuentry|submenu)|^[[:space:]]+(linux|initrd)" \
  /mnt/root/boot/grub/grub.cfg
```

Check the EFI boot entry:

```bash
sudo efibootmgr -v
```

## Step 8 — Clean unmount and reboot

```bash
sudo sync
for d in run sys/firmware/efi/efivars sys proc dev/pts dev; do
  sudo umount /mnt/root/$d
done
sudo umount /mnt/root/boot/efi
sudo umount /mnt/root/boot
sudo umount /mnt/root

sudo vgchange -an ubuntu-vg
sudo cryptsetup close dm_crypt-0
```

Reboot into the installed system.

## Step 9 — Post-boot checks

```bash
findmnt /boot/efi
journalctl -b -p err
dpkg --audit
sudo apt --fix-broken install
```

Confirm:

- no `Key was rejected by service` module errors
- `/boot/efi` is mounted
- display manager/login works normally
- optional: run `sudo apt autoremove` later to drop unused fallback kernels

---

