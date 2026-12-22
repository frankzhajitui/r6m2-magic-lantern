# Magic Lantern for Canon EOS R6 Mark II (firmware 1.6.0)

**Unofficial / experimental port.** Not affiliated with the official Magic Lantern project. Use entirely at your own risk — loading code from a `BOOTDISK` card can leave the camera in a state that requires service.

## Status — bootable (2026-12-22)

This repository contains a **bootable** Magic Lantern build for the **Canon EOS R6 Mark II** on firmware **1.6.0** (`0x829A29EC`).

Download: **`r6m2-ml-2026-12-22.zip`**

Modules that load and initialize on-camera:

- `shutter.mo` — custom electronic-shutter sound (RAM-only pointer-swap into the AudioSE context; restored on power-off)
- `lua.mo` — Lua scripting (scripts in `ML/SCRIPTS/`)
- `doom.mo` — Doom game (requires your own `DOOM1.WAD`, not included)

A Chinese UI build is included in `ML/ZH/`.

## Install

1. Copy `autoexec.bin` and the `ML/` folder to the SD card root.
2. Enable `BOOTDISK` on the card.
3. Insert the card and power on.

## Recovery

Remove the card / disable `BOOTDISK` and reboot. The shutter-sound swap is RAM-only and is restored by a normal power cycle.

## History

- `r6m2-ml-2026-12-22.zip` — the bootable build (this update).
- `r6m2-fw-port-2026-12-18.zip` — the earlier research snapshot (non-bootable skeleton + notes).

## Warning

This is an unofficial port for a camera with no official ML support. It can hang or brick the camera. All experimentation is at your own risk.
