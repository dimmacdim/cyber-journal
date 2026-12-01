# Proof: dual boot (Windows + Debian)

All right, so this is the proof that my laptop actually dual boots Windows and Debian. Everything here was pulled straight from Debian while I was booted into it, so it's not just partitions sitting there, Debian is actually running.

Note to self: I took out my username, hostname, laptop model, IP and the disk/partition IDs before putting this up.

## 1. Debian is the OS that's running

`fastfetch` from inside Debian:

```
OS: Debian GNU/Linux 13 (trixie) x86_64
Kernel: Linux 6.12.118+deb13-amd64
Packages: 1636 (dpkg)
Shell: bash 5.2.37
DE: GNOME 48.7
WM: Mutter (Wayland)
CPU: 12th Gen Intel(R) Core(TM) i7-1270P (16) @ 4.80 GHz
GPU: Intel Iris Xe Graphics @ 1.40 GHz [Integrated]
Memory: 31.00 GiB
Disk (/): 544.99 GiB - ext4
```

## 2. Windows and Debian on the same drive

`lsblk -f` from Debian:

```
NAME        FSTYPE   SIZE   MOUNTPOINTS
nvme0n1            953.9G
├─nvme0n1p1 vfat     200M                 <- Windows EFI partition
├─nvme0n1p2           16M                 <- Microsoft reserved
├─nvme0n1p3 ntfs   366.8G                 <- Windows (C:)
├─nvme0n1p4 ntfs     895M                 <- Windows recovery
├─nvme0n1p5 vfat     977M   /boot/efi     <- Debian EFI partition
├─nvme0n1p6 ext4   554.8G   /             <- Debian root
└─nvme0n1p7 swap    30.2G   [SWAP]        <- Debian swap
```

So basically one NVMe drive split in two: the NTFS bits are Windows, and the ext4 + swap are Debian, which is mounted and running right now.

## 3. Both are in the UEFI boot menu

`efibootmgr` from Debian (cut down to the bits that matter):

```
BootCurrent: 0001
BootOrder: 0001,0000,...
Boot0000* Windows Boot Manager   HD(1,GPT,...)/File(\EFI\Microsoft\Boot\bootmgfw.efi)
Boot0001* debian                 HD(5,GPT,...)/File(\EFI\debian\shimx64.efi)
```

What this shows:

- `Boot0000` is Windows Boot Manager, on partition 1 (the Windows EFI one).
- `Boot0001` is Debian, booting through `shimx64.efi` (that's the Secure Boot shim) on partition 5.
- `BootCurrent: 0001` means the machine was booted into Debian when I ran this.
- Debian is first in the boot order, so GRUB comes up first and I pick Windows or Debian from there.

## 4. The GRUB boot menu

Photo of the boot menu I get when I turn the laptop on:

![GRUB menu showing Debian and Windows Boot Manager](grub-menu.jpg)

It shows Debian GNU/Linux, Windows Boot Manager (on /dev/nvme0n1p1) and UEFI Firmware Settings, so I can pick either OS every time I boot.

Note to self: I stripped the location and phone info out of the photo before uploading.
