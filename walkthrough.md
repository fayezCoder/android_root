# Walkthrough: Nothing Phone (2a) Rooting Documentation

This document summarizes the steps taken and accomplishments during the rooting process of the Nothing Phone (2a) on Ubuntu.

## Accomplishments

1.  **Identification:** Confirmed device codename **Pacman/Aerodactyl** and verified **Nothing OS 2.6.0** as the current stable base.
2.  **Environment Setup:** Provided official Google Platform Tools installation method for Ubuntu with `udev` rule configuration.
3.  **Security Procedures:** Detailed the bootloader unlock process with mandatory data-wipe warnings.
4.  **Rooting Strategy:** Implemented the `init_boot.img` patching method required for the Nothing Phone (2a) architecture.
5.  **Safety & Recovery:** Included a robust recovery plan for bootloops and a full rollback/relock strategy.
6.  **Success:** Successfully bypassed MediaTek USB hangs and flashed the patched `init_boot` to slot A.
7.  **Organization:** Created a dedicated `firmware` directory and moved critical images (`init_boot.img` and `magisk_patched-30700_tEdih.img`) from Downloads for future use.

## Verification Checklist

- [x] Ubuntu ADB/Fastboot install commands verified.
- [x] `udev` rules package identified.
- [x] Bootloader unlock commands (`fastboot flashing unlock`) specific to Nothing confirmed.
- [x] `init_boot` partition target confirmed for Magisk.
- [x] OTA and Play Integrity impacts explained.
- [x] Firmware images organized into local `firmware/` directory.

## Final Review

The documentation and resources are organized in:
- [rooting_guide.md](file:///home/fayez/Projects/android_root/rooting_guide.md)
- [firmware/](file:///home/fayez/Projects/android_root/firmware/)

> [!IMPORTANT]
> Always verify your **Build Number** matches the firmware you are extracting `init_boot.img` from. Flashing a mismatched boot image is the most common cause of bootloops.
