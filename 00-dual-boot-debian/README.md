# 00 – Dual booting Debian 13 with Windows 11

**Date:** 1 Dec 2026

## Why

So I wanted to actually start learning Linux properly, since pretty much everything in cyber runs on it, but I still need Windows for other stuff. Dual boot means I get both on the same laptop and just pick one when I turn it on.

## What I did

I followed this guide: [How to Dual Boot Debian Linux 13 and Windows 11 (NEW GUIDE)](https://youtu.be/PAWzoDgVgyY) by Ksk Royal.

1. **Made a System Restore Point** in Windows first, just in case something went wrong.
2. **Shrank the Windows partition** in Disk Management to free up space for Debian.
3. **Downloaded Debian 13 (trixie)**, the full DVD ISO, from debian.org.
4. **Made a bootable USB with Rufus** using the ISO.
5. **Changed the BIOS settings** so the laptop would boot from the USB.
6. **Installed Debian** into the free space I made, next to Windows. Configuring it was very easy.
7. Now when I turn the laptop on, **GRUB comes up and I pick Debian or Windows**.

## Proof

All the proof is in [proof.md](proof.md). It was pulled from inside Debian and shows:

- Debian 13 actually running (`fastfetch`)
- Windows and Debian partitions on the same drive (`lsblk -f`)
- Both Windows Boot Manager and Debian in the UEFI boot menu, with Debian booted at the time (`efibootmgr`)

## What went wrong and how I fixed it

Nothing really went wrong. Everything was smooth from start to finish.

## What I learned

- The whole process of installing Debian, from downloading the ISO, to putting it on my USB with Rufus, booting from it, configuring it, and in the end running it as a dual boot.
- Always make a restore point before messing with partitions, so you've got a way back.
- You have to make free space by shrinking Windows first, so Debian has somewhere to go without wiping anything.
- The laptop uses UEFI, so each OS has its own boot entry, and GRUB is what lets me choose between them.
