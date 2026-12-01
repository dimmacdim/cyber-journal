# 00 · Dual boot Debian + Windows 11

**Date:** 2026-12-01
**Roadmap topics:** Operating Systems (Windows, Linux) · Installation and Configuration · Understand Permissions

## What I did

Installed Debian Linux alongside Windows 11 Pro on a single 1 TB NVMe SSD, so the laptop can boot into either one.
Both systems use UEFI with a GPT partition table.

## Evidence (collected from the Windows side)

Partition table, read with PowerShell `Get-Partition`:

```text
Partition  Size      GPT type GUID                           Meaning
---------  --------  --------------------------------------  ---------------------------------
1          0.2 GB    c12a7328-f81f-11d2-ba4b-00a0c93ec93b    EFI System Partition (Windows)
2          < 0.1 GB  e3c9e316-0b5c-4db8-817d-f92df00215ae    Microsoft Reserved
3          366.8 GB  ebd0a0a2-b9e5-4433-87c0-68b6b72699c7    Windows C: (NTFS)
4          0.9 GB    de94bba4-06d1-4d40-a16a-bfd50179d6ac    Windows Recovery
5          1 GB      c12a7328-f81f-11d2-ba4b-00a0c93ec93b    EFI System Partition (second, Debian's)
6          554.8 GB  0fc63daf-8483-4772-8e79-3d69d8477de4    Linux filesystem (Debian root)
7          30.2 GB   0657fd6d-a4ab-43c4-84e5-0933c84b4f4f    Linux swap
```

What this proves:

- `0fc63daf-…` is the standard GPT type for a **Linux filesystem**. Windows can't read it, so it shows as "Unknown".
- `0657fd6d-…` is the standard GPT type for **Linux swap**.
- A **second EFI System Partition** (1 GB) holds the Debian bootloader (GRUB), separate from the Windows one.
- Windows keeps its own system, reserved, C: and recovery partitions untouched, so both systems boot from the same disk.

## Evidence still to add (from the Debian side)

- [ ] Photo of the GRUB boot menu showing both Debian and Windows Boot Manager
- [ ] Output of `lsblk -f` (partitions and file systems)
- [ ] Output of `sudo efibootmgr -v` (both UEFI boot entries)
- [ ] Output of `fastfetch` (install with `sudo apt install fastfetch`)

> Before pasting: remove serial numbers, UUIDs you don't need, your username, hostname and any IP addresses.

## Problems and fixes

- _To fill in: anything that went wrong during the install (Secure Boot, BitLocker, partition sizing, Wi-Fi drivers) and how I fixed it._

## What I learned

- GPT partition types identify what each partition is for, even when the OS can't read the file system.
- UEFI systems boot from an EFI System Partition; a dual boot can share one or use two, as here.
