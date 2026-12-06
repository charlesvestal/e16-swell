# Swell

**A snapshot-morphing performance controller for the OXI E16.**

Store the state of every knob in a snapshot. Trigger another scene, on the next bar / cycle boundary, with a configurable fade length and curve.

Swell is a native app for the [E16 Launcher](https://github.com/charlesvestal/e16-sdk-examples)
firmware. A web editor sets up the mapping and shows everything live.

<p align="center">
  <img src="docs/images/play.png" width="300" alt="Swell playing: layer A's values on the rings, CUTOFF at 84 on the OLED">
  <img src="docs/images/armed.png" width="300" alt="Slot 5 armed: white dots on the rings show where each value is heading">
  <img src="docs/images/slots.png" width="300" alt="Shift held: the rings show the slots, slot 8 armed and spinning">
</p>

<p align="center"><em>Playing · a slot armed, with each value's target shown as a white dot · Shift: the slots</em></p>

## What it does

- **32 controls and 16 toggles:** the 16 encoders on 2 layers, plus the encoder pushes.
- **15 snapshots per bank, 16 banks:** each bank has its own mapping, slots, tempo and cycle.
- **Drops and jumps:**
  - **Drops** land on the cycle boundary, every 1, 2, 4, 8 or 16 bars.
  - **Jumps** happen now, or on the next beat or bar.
  - **Fade lengths:** cut, 1 or 2 beats, or 1, 2, 4 or 8 bars.
  - **Curves:** linear, ease, S, or hold-then-cut.
- **Hands-on override:** turn a knob during a fade and it drops out of the fade.
- **Outputs:**
  - **Message types:** CC (7 or 14 bit) or NRPN (7 or 14 bit), with any range, inverted if you like.
  - **Ports:** any of TRS 1, TRS 2 and USB.
  - **Fades never pile up:** a fade sends the latest value, never a queue of stale ones.
- **Clock:**
  - It follows MIDI clock from USB or TRS (Start, Stop, Continue, Song Position).
  - With no clock coming in, it falls back to an internal tempo without losing its place.
  - It can send its own clock out.
- **The editor:** one HTML file, using Web MIDI over USB.
  - **Live view:** the 32 rings with their targets, the cycle countdown, and click-to-arm.
  - **Setup:** a table for every control, toggle and slot.
- **Setup on the E16 too:** every setting is also on two settings pages on the E16 itself.

<p align="center">
  <img src="docs/images/editor-live.png" width="900" alt="The editor's live view: bank list, 32 rings with values and targets, toggles, 15 slots">
</p>

## Get it running

Swell runs on the E16 Launcher firmware at
[`71f2c88`](https://github.com/charlesvestal/e16-sdk-examples/commit/71f2c88) or later, which has the leave prompt.

**The easy way:** open the [Swell Installer](https://charlesvestal.github.io/e16-swell/)
in Chrome or Edge, with the E16 on USB. It puts the launcher and Swell on the
E16 for you, with no tools to install.

**By hand**, the same way on Windows, macOS and Linux:

1. **Download** from the [latest release](https://github.com/charlesvestal/e16-swell/releases/latest):
   - `swell.e16app`: the app
   - `launcher.bin`: the launcher firmware it runs on
   - `e16_upload.py`: the tool that puts the launcher on the E16
   - `swell-editor.html`: the editor

   Or build them yourself: see [Building](#building).
2. **Put the launcher on the E16** (once). You need
   [Python 3](https://www.python.org/downloads/) (on Windows, tick *Add Python to PATH* in the installer)
   and its MIDI library: `pip install python-rtmidi`.
   With the E16 off, hold encoders 15 and 16 and press Shift to turn it on.
   It shows up as "E16 FW Update". Then, in the folder with the downloads, run:

   ```sh
   python e16_upload.py upload launcher.bin
   ```

   (On macOS and Linux it's `python3`.)
3. **Install Swell:** on the E16, pick *Disk mode* from the launcher menu, copy
   `swell.e16app` to `/apps/` on the drive that appears, and eject.
4. **Play:** start **swell** from the menu.

Out of the box every bank sends CC 20–35 (layer A) and CC 40–55 (layer B) on
channel 1 to TRS 1 and USB, and the toggles send CC 80–95. Open
`swell-editor.html` (or [`editor/index.html`](editor/index.html)) in Chrome or Edge to change any of it.

## The controls

| | |
|---|---|
| **Turn** | changes that control (on the current layer) |
| **Push + turn** | fine steps |
| **Push** | flips that encoder's toggle |
| **Shift held** (or tapped, to latch) | the encoders become the slots |
| Shift + **push** 1–15 | **arm** that slot to drop at the end of the cycle; push again to **jump** now |
| Shift + **hold** 1–15, release | **store** the current state into that slot |
| Shift + **turn** 1–15 | that slot's fade length (push + turn: its curve) |
| Shift + push / turn 16 | layer A/B / bank |
| **Hold** a push 1 s (no turn) | that knob's settings page: what it sends, its toggle, its name |
| Shift + **hold** 16 | the bank's settings page: cycle, jump quantize, tempo, clock out, channel and ports for everything |
| Shift held on its own for 5 s | the launcher's prompt to leave (encoder 1 leaves, Swell saves first) |

<p align="center">
  <img src="docs/images/fade.png" width="260" alt="A 4-bar fade to slot 4 in progress, with a progress bar on the OLED">
  <img src="docs/images/store.png" width="260" alt="Holding slot 6: RELEASE: STORE → S06">
  <img src="docs/images/prompt.png" width="260" alt="The launcher's prompt: Leave swell? Push encoder 1: leave. Let go of Shift: stay">
</p>

<p align="center"><em>A fade in progress · storing a slot · leaving</em></p>

The [manual](docs/manual.md) covers everything: the screen, the rings, the
editor, saving, and the limits.

## Building

1. **Install the tools:**
   - [Git](https://git-scm.com/downloads)
   - [CMake](https://cmake.org/download/)
   - [Ninja](https://github.com/ninja-build/ninja/releases)
   - [Python 3](https://www.python.org/downloads/)
   - the [Arm GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads), the `arm-none-eabi` version for your computer (on Windows, let the installer add it to PATH)
2. **Build:** in a terminal (Command Prompt or PowerShell on Windows), run:

   ```sh
   git clone --recursive https://github.com/charlesvestal/e16-swell.git
   cd e16-swell
   cmake -S . -B build -G Ninja
   cmake --build build                  # build/swell.e16app

   cd external/e16-sdk-examples
   cmake -S . -B build -G Ninja -DE16_DEV_CONSOLE=OFF
   cmake --build build                  # build/launcher.bin
   ```

   On macOS and Linux, `make` in `e16-swell` does the first build too.
   The uploader is `external/e16-sdk-examples/external/E16-SDK/tools/e16_upload.py`.

To make a release, push a tag like `v1.0.0`. The
[release workflow](.github/workflows/release.yml) builds both, attaches the files, and puts the installer, the editor and the files on GitHub Pages.
Its test checks the installer's SysEx against `e16_upload.py`:
`node test/flasher_test.mjs path/to/launcher.bin`.

## Repository

| | |
|---|---|
| `src/core/` | the engine: portable C, no hardware, no allocation. The headers are the spec, including the bank file format (`store.h`) and the editor protocol (`proto.h`) |
| `src/app.c`, `src/ui.c` | the E16 front end: the controls, rings, OLED and files |
| `editor/index.html` | the web editor (single file, no dependencies) |
| `flasher/index.html` | the web installer: flashes the launcher over SysEx and copies Swell to the E16's drive |
| `test/` | host tests for the engine and protocol, and a check of the editor's JavaScript codec against the C one |
| `docs/` | the [manual](docs/manual.md), the [design](docs/design.md), screenshots |
| `external/e16-sdk-examples` | the E16 Launcher (submodule): the app SDK, toolchain file and font |

```sh
make test     # host tests (a C compiler; Node for the editor's)
```

The screenshots come from the launcher's web mirror
(`external/e16-sdk-examples/tools/mirror`) and the editor, both connected to
a real E16, captured with `tools/screenshot.mjs`.

## Credits

Written by Charles Vestal with [Claude Code](https://claude.com/claude-code).
It's based on OXI Instruments' [E16 SDK](https://github.com/OXI-Instruments/E16-SDK).
Swell isn't affiliated with OXI Instruments or Neuzeit Instruments.

MIT licensed, see [LICENSE](LICENSE).
