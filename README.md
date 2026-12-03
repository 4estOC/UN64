# UN64 — Unleashed 64

Unleashed 64 is a project to run all N64 games Unleashed on overclocked hardware.

## ⬇️ Download UN64 Patcher v0.096

**[Download UN64 Patcher.exe](https://github.com/4estOC/UN64/raw/main/UN64%20Patcher.exe)** · [Supported games](Supported%20Games.txt) · [Release notes](https://github.com/4estOC/UN64/releases/tag/v0.096)

A standalone Windows app (Windows 7 or later, 64-bit). No installer and nothing else to download: run the exe.

**Linux and macOS:** command-line versions (same games and patches, run in a terminal) are attached to the
[v0.096 release](https://github.com/4estOC/UN64/releases/tag/v0.096) - Linux x64 / ARM64, macOS Apple silicon / Intel.

Windows SmartScreen may warn the first time because the exe isn't code-signed: click **More info → Run anyway**.

## What it does

UN64 Patcher patches Nintendo 64 ROMs — **66 games in 96 ROM releases**. Depending on the game it can:

- widen the 3D camera to **3:2, 16:10, 16:9 or 21:9**
- raise the resolution: **480i**, **Hx2 / Vx2** (the game itself draws twice the width / height), and the native
  signals **360i** (60 Hz), **270p** and **540i** (50 Hz PAL)
- lift the frame-rate cap: **Unleashed** (every cap lifted at correct game speed) or up to **40 / 50 / 60 fps** (Ocarina of Time: up to 60 by
  frame interpolation)
- increase the **draw distance** (1.00 – 2.50×, or Unleashed) and halve or remove cutscene **black bars**
- write a **Datel File** (`.datel` codes for the SummerCart64 menu) instead of a patched ROM

It is built and tuned for the **Analogue 3D** running games in Unleashed mode. See
[Supported Games.txt](Supported%20Games.txt) for which game supports which feature.

## How to use

1. Run **UN64 Patcher.exe**.
2. **Source**: add your ROMs, or drag files or folders onto the window.
3. **Destination** (optional): choose where the patched ROMs are saved. By default they go next to the originals.
4. Pick the options — or click the **Unleashed 64** logo for 16:9, Vx2, Unleashed fps, draw distance Unleashed and
   half black bars — choose the **Output**, then click **Patch all** (**Create file** for a Datel File).

The original ROM is never changed; the patcher writes a patched copy. Many options need an **Expansion Pak**.

## No game data included

This repository and the download contain **no ROMs, game assets or decompiled code**. You need your own unmodified
ROM dumps (`.z64`, `.v64` or `.n64`).

All patches are experimental and largely untested on real hardware. Use at your own risk.
