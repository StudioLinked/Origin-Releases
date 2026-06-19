# Origin™ — Installers

**A collection of instruments that never existed.** Origin is a VST3 / AU / Standalone
synthesizer by **OpenBeat.AI**. This repository hosts the public installers; the source
code is maintained privately.

## Download

Grab the latest from the [**Releases**](https://github.com/StudioLinked/Origin-Releases/releases/latest) page:

| Platform | File | Notes |
|---|---|---|
| **macOS** (Intel + Apple Silicon) | `Origin-0.1.1.pkg` | Signed & **Apple-notarized** |
| **Windows** 10/11 (64-bit) | `Origin-0.1.1-Windows-Setup.exe` | Inno Setup installer |

## Install

- **macOS** — open `Origin-0.1.1.pkg` and follow the installer. It installs the Audio Unit to
  `/Library/Audio/Plug-Ins/Components`, the VST3 to `/Library/Audio/Plug-Ins/VST3`, and the
  Standalone app to `/Applications`. The package is notarized, so it opens with no Gatekeeper
  warnings. Re-scan plug-ins in your DAW if needed.
- **Windows** — run `Origin-0.1.1-Windows-Setup.exe`. It installs the VST3 into the system
  VST3 folder (`C:\Program Files\Common Files\VST3`). The installer is unsigned, so Windows
  SmartScreen may show a prompt — choose **More info → Run anyway**.

**Requirements:** macOS 10.13+ or Windows 10/11 (64-bit), and a VST3 or Audio Unit host
(Logic, Ableton Live, FL Studio, Reaper, Studio One…). Also runs as a standalone app.

## What it is

A 16-voice synthesizer whose presets feel like discovering instruments that never existed —
*Crystal Guitar*, *Neon Piano*, *Shadow Choir*, *Gravity Bells*, *Ocean Brass*, *Ghost
Strings*… Highlights:

- **300 presets** across 12 instrument categories, plus a **Discover** button that invents
  and names a brand-new instrument.
- **DAW-synced arpeggiator** (Up / Down / Up-Down / Random / As-Played / Chord; rate, octaves,
  gate, swing, hold).
- **Convolution reverb**, **tempo-synced delay**, and **phaser**.
- The **Universe Creator** — a living-universe visualizer where every preset is its own
  solar system.

---

© OpenBeat.AI
