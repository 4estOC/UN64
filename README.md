# UN64 — Unleashed 64

Unleashed 64 is a project to run all N64 games Unleashed on overclocked hardware.

## ⬇️ Download UN64 Patcher v0.215

**[Download from the Releases page](https://github.com/4estOC/UN64/releases)** · [Supported games](Supported%20Games.txt)

- **Windows**: run `UN64 Patcher.exe`. If SmartScreen warns, click **More info → Run anyway**.
- **Linux / macOS**: unpack and run `un64-patcher`. It opens in your web browser.

## What it does

UN64 Patcher patches Nintendo 64 ROMs — **118 games, 215 ROMs**. Depending on the game it can:

- widen the 3D camera to **3:2, 16:10, 16:9 or 21:9**
- raise the resolution: **480i**, **Hx2 / Vx2** (the game itself draws twice the width / height), **360i**, and
  **270p / 540i** for European ROMs (50 Hz)
- lift the frame-rate cap: **Unleashed** (every cap lifted at correct game speed) or up to **40 / 60 fps**
  (50 on European ROMs), in some games by frame interpolation
- increase the **draw distance** (1.01 – 2.50×, or Unleashed) and halve or remove cutscene **black bars**
- make computer opponents fairer in a few games (**Ai fix**)
- write a **Datel File** (`.datel` codes for the SummerCart64 menu) instead of a patched ROM

It is built and tuned for the **Analogue 3D** running games in Unleashed mode. See
[Supported Games.txt](Supported%20Games.txt) for which game supports which feature.

## How to use

1. Run **UN64 Patcher**.
2. **Source**: add your ROMs, or drag files or folders onto the window.
3. **Destination** (optional): choose where the patched ROMs are saved. By default they go next to the originals.
4. Pick the options — or use a preset:
   - the **Unleashed 64** logo: 16:9, Vx2, Unleashed fps, draw distance Unleashed, half black bars
   - the **A3D+** switch (Analogue 3D+): 16:9, Vx2, up to 60 fps, original draw distance, half black bars
5. Choose the **Output**, then click **Patch all** (**Create file** for a Datel File).

The original ROM is never changed; the patcher writes a patched copy. Many options need an **Expansion Pak**.

## No game data included

This repository and the downloads contain **no ROMs, game assets or decompiled code**. You need your own
unmodified ROM dumps (`.z64`, `.v64` or `.n64`).

All patches are experimental and largely untested on real hardware. Use at your own risk.
