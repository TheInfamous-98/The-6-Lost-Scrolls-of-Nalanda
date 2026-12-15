# The Six Lost Scrolls — Nalanda Edition

Windows 10 / 11 (64-bit) packaged release (`The-Six-Lost-Scrolls-Nalanda-Windows-x64-R3`).

## Cloning & Installation

This repository uses **Git LFS** for large binary assets (`SixLostScrolls.exe`, `app.asar`, and `openvino_intel_npu_compiler.dll`).

> **Note:** Do not use GitHub's **Download ZIP** button—it only downloads Git LFS pointer files instead of the actual binaries.

1. Install [Git LFS](https://git-lfs.com/) if you don't already have it:
   ```powershell
   git lfs install
   ```
2. Clone the repository:
   ```powershell
   git clone https://github.com/TheInfamous-98/The-6-Lost-Scrolls-of-Nalanda.git
   ```
3. Move or copy the `Six Lost Scrolls` folder to a short local path (for example, `C:\Games\Six Lost Scrolls`). Keep `Launchpad.exe` and the `Game` folder together.

## How to Play

1. Open the `Six Lost Scrolls` folder and double-click **`Launchpad.exe`**.
2. Select **Play game** (you can also create a desktop shortcut from the launchpad).
   - A direct fallback executable is `Six Lost Scrolls\Game\SixLostScrolls.exe`, though `Launchpad.exe` is recommended for the existing save location and offline game settings.
   - This build is unsigned, so Windows may show a publisher warning on first launch.

### Requirements & Save Location
- **OS:** Windows 10 or Windows 11 (64-bit)
- **Runtime:** Microsoft .NET Framework 4.x (for `Launchpad.exe`) and WebGL 2 support
- **Save Profile:** Stored locally outside the game folder at `%LOCALAPPDATA%\Leathmind\Part11Review` (no personal saves are included in this repository)

## Controls & Nalanda Gameplay

- **`F11`** — Toggle fullscreen
- **`Esc`** — Pause the game

### Nalanda Runner Sequence
After the Collector fight, Meera runs toward the Last Library for 60 seconds:
- **Change lanes:** `Left` / `Right` or `A` / `D` (or swipe)
- **Jump (rubble):** `Up`, `W`, or `Space`
- **Slide (under vines):** `Down` or `S` (press `Down` in midair to drop quickly into a slide)
- Collect keys and pages along the run. If you miss a required move, complete it at the final gate and choose **Reunite with Dadu** to finish the story.

### Unlocks
- Completing each region unlocks its scarf and outfit in the wardrobe mirror in Dadu's study.
- Finishing the run earns **Keeper of Dawn** and **Starweave**.
- Collecting all six keys in one run without stumbling earns **Eclipse**.

## Offline Hint System (Chotu)

Chotu's local hint files and offline ranking model are bundled under `Six Lost Scrolls/Game/resources/chotu/`:
- Powered locally via `openvino-genai-node` (`^2026.5.1`) and an INT8 OpenVINO-quantized `cross-encoder/ms-marco-TinyBERT-L-2-v2` model (Apache-2.0) to rank reviewed hint candidates without generated dialogue.

## Repository Structure

```text
.
├── .gitattributes                # Git LFS tracking rules
├── README.md
└── Six Lost Scrolls/
    ├── Launchpad.exe             # Recommended game launcher
    ├── START HERE.txt            # Release & gameplay notes
    └── Game/
        ├── SixLostScrolls.exe    # Game executable (Git LFS)
        └── resources/
            ├── app.asar          # Packaged app bundle (Git LFS)
            └── chotu/            # Local OpenVINO hint ranking assets
```
