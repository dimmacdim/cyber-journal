# 00 · Dual booting Debian with Windows 11

**Date:** 2026-12-01
**Roadmap topics:** Operating Systems (Windows, Linux), Installation and Configuration, Understand Permissions

## What I did

So I put Debian on my Windows laptop as a dual boot. Both of them are on the same 1 TB SSD, and when I turn the laptop on I can pick which one I want to boot into. It's all UEFI with a GPT partition table.

## Proof (from the Windows side)

I checked the partitions from Windows with PowerShell (`Get-Partition`) and this is what's on the drive:

```text
Partition  Size      GPT type GUID                           What it is
---------  --------  --------------------------------------  ---------------------------------
1          0.2 GB    c12a7328-f81f-11d2-ba4b-00a0c93ec93b    EFI System Partition (Windows)
2          < 0.1 GB  e3c9e316-0b5c-4db8-817d-f92df00215ae    Microsoft Reserved
3          366.8 GB  ebd0a0a2-b9e5-4433-87c0-68b6b72699c7    Windows C: (NTFS)
4          0.9 GB    de94bba4-06d1-4d40-a16a-bfd50179d6ac    Windows Recovery
5          1 GB      c12a7328-f81f-11d2-ba4b-00a0c93ec93b    EFI System Partition (the second one, Debian's)
6          554.8 GB  0fc63daf-8483-4772-8e79-3d69d8477de4    Linux filesystem (Debian)
7          30.2 GB   0657fd6d-a4ab-43c4-84e5-0933c84b4f4f    Linux swap
```

What this shows:

- `0fc63daf-…` is the standard code for a Linux filesystem. Windows can't read it, so it just says "Unknown". That's Debian.
- `0657fd6d-…` is the code for Linux swap.
- There's a second EFI partition (1 GB) that has Debian's boot loader (GRUB) on it, separate from the Windows one.
- All the Windows partitions are still there and untouched, so both systems live on the same drive.

## Still to add (from Debian)

- [ ] A photo of the GRUB menu with both Debian and Windows Boot Manager on it
- [ ] Output of `lsblk -f`
- [ ] Output of `sudo efibootmgr -v`
- [ ] Output of `fastfetch` (`sudo apt install fastfetch`)

> Note to self: take out serial numbers, my username, hostname and any IP addresses before I paste anything in.

## What went wrong and how I fixed it

Nothing really went wrong. Everything was smooth from start to finish.

## What I learned

- How to do the whole process of installing Debian: downloading the Debian ISO, putting it onto my USB with Rufus, booting from the USB, then configuring the install, which was very easy, and in the end running it as a dual boot next to Windows.
- Every GPT partition has a type code that tells you what it's for, even if your OS can't actually read what's inside it.
- UEFI boots from an EFI System Partition, and with a dual boot you can either share one or have two like I do.
