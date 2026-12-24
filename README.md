# Magic Lantern for Canon EOS R6 Mark II (firmware 1.6.0)

**Unofficial / experimental port.** Not affiliated with the official Magic Lantern project. Use entirely at your own risk — loading code from a `BOOTDISK` card can leave the camera in a state that requires service.

Bootable build for the **Canon EOS R6 Mark II** on firmware **1.6.0** (`0x829A29EC`).

Download: **`r6m2-ml-2026-12-24.zip`**

## Feature status

**Working**

- **Screenshot** — Debug → "Screenshot - 10s": ML graphics + FaceYuv live view → `VRAMx.BMP` on the card.
- **Custom electronic-shutter sound** (`shutter.mo`, RAM-only pointer-swap; restored on power-off).
- **Lua scripting** (`lua.mo`, scripts in `ML/SCRIPTS/`).
- **Doom game** (`doom.mo`, requires your own `DOOM1.WAD` — not included).
- **LiveView overlays** — Global Draw, Spotmeter, False color, Waveform, Vectorscope, Cropmarks (FaceYuv-based).

**In development**

- **Screen recording** (录屏) — not done yet.
- **Raw video** (raw视频) — `crmraw.mo` / `crmprobe.mo` are experimental.

## Install

1. Copy `autoexec.bin` and the `ML/` folder to the SD card root.
2. Enable `BOOTDISK` on the card.
3. Insert the card and power on.

## Recovery

Remove the card / disable `BOOTDISK` and reboot.

## History

- `r6m2-ml-2026-12-24.zip` — screenshot enabled; raw video modules (experimental).
- `r6m2-ml-2026-12-22.zip` — first bootable build (shutter/lua/doom).
- `r6m2-fw-port-2026-12-18.zip` — research snapshot (non-bootable).

## Warning

This is an unofficial port for a camera with no official ML support. It can hang or brick the camera. All experimentation is at your own risk.
