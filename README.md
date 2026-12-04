# UN64 — Unleashed 64

Unleashed 64 is a project to run all N64 games Unleashed on overclocked hardware.

## ⬇️ Download UN64 Patcher v0.099

**[Download from the Releases page](https://github.com/4estOC/UN64/releases)** · [Supported games](Supported%20Games.txt)

- **Windows** (7 or later, 64-bit): `UN64 Patcher.exe` - a standalone app. No installer and nothing else to
  download: run the exe. Windows SmartScreen may warn the first time because the exe isn't code-signed: click
  **More info → Run anyway**.
- **Linux** (x64 / ARM64) and **macOS** (Apple silicon / Intel): one download each, the same window and the same
  functions - run `un64-patcher` and the window opens in your web browser (served from your own computer only). It
  also patches from the command line. See the README in the download.

## What it does

UN64 Patcher patches Nintendo 64 ROMs — **69 games in 99 ROM releases**. Depending on the game it can:

- widen the 3D camera to **3:2, 16:10, 16:9 or 21:9**
- raise the resolution: **480i**, **Hx2 / Vx2** (the game itself draws twice the width / height), and the native
  signals **360i** (60 Hz), **270p** and **540i** (50 Hz PAL)
- lift the frame-rate cap: **Unleashed** (every cap lifted at correct game speed) or up to **40 / 60 fps**, and
  up to **50 fps** with the 50 Hz resolutions (Ocarina of Time, Majora's Mask, Star Fox 64, Super Mario 64,
  Paper Mario, Kirby 64, Wave Race 64, Castlevania: Legacy of Darkness, Mega Man 64, Hydro Thunder,
  007: The World Is Not Enough and Donkey Kong 64: up to 60 by frame interpolation)
- increase the **draw distance** (1.01 – 2.50×, or Unleashed) and halve or remove cutscene **black bars**
- write a **Datel File** (`.datel` codes for the SummerCart64 menu) instead of a patched ROM

It is built and tuned for the **Analogue 3D** running games in Unleashed mode. See
[Supported Games.txt](Supported%20Games.txt) for which game supports which feature.

## How to use

1. Run **UN64 Patcher** (Windows: `UN64 Patcher.exe`; Linux / macOS: `un64-patcher`).
2. **Source**: add your ROMs (or click the empty ROM list), or drag files or folders onto the window.
3. **Destination** (optional): choose where the patched ROMs are saved. By default they go next to the originals.
4. Pick the options — or use a preset:
   - the **Unleashed 64** logo: 16:9, Vx2, Unleashed fps, draw distance Unleashed, half black bars
   - the **A3D+** switch (under the logo, Analogue 3D+): on = 16:9, Vx2, up to 60 fps, draw distance off, half black bars, locked until switched off (each menu still offers Original; the frame rate also up to 40)
5. Choose the **Output**, then click **Patch all** (**Create file** for a Datel File).

The original ROM is never changed; the patcher writes a patched copy. Many options need an **Expansion Pak**.

## No game data included

This repository and the downloads contain **no ROMs, game assets or decompiled code**. You need your own
unmodified ROM dumps (`.z64`, `.v64` or `.n64`).

All patches are experimental and largely untested on real hardware. Use at your own risk.
