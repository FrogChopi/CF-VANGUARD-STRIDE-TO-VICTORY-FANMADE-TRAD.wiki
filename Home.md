# CF Vanguard: Stride to Victory — Fan Translation

Welcome to the wiki for the Japanese-to-English fan translation project of **Cardfight!! Vanguard: Stride to Victory!!** (3DS, FuRyu).

This wiki documents the reverse-engineering work on the ROM (extraction, file formats, patching) as well as translation progress tracking.

## Where to start?

- **Just want to extract/rebuild the ROM?** → [Guides/ROM_MANAGEMENT](Guides/ROM_MANAGEMENT)
- **Want to understand the full RE pipeline (extraction, IDA, patching)** → [Guides/WALKTHROUGH](Guides/WALKTHROUGH)
- **Translating text and looking for conventions (kana/kanji, color tags, symbols)** → [Translation/NOTES](Translation/NOTES)
- **Want to know the translation status file by file** → [Tracking/RTZ_LIST](Tracking/RTZ_LIST)
- **Looking to understand a specific file format (`code.bin`, `.ctpk`, `.rtz`)** → see [Formats](#formats)

## Wiki structure

| Folder | Content |
|---|---|
| [Guides/](Guides/WALKTHROUGH) | Step-by-step procedures: ROM extraction, rebuilding, full RE pipeline with IDA |
| [Formats/](Formats/RTZ) | Technical documentation of the game's file formats (`code.bin`, `.ctpk`, `.rtz`) |
| [Translation/](Translation/NOTES) | Conventions and tips for translating the Japanese text (tags, symbols, machine translation tools) |
| [Tracking/](Tracking/RTZ_LIST) | File-by-file translation progress tracking (`.rtz`) |

## Project overview

The game is distributed as a `.cia` and is made of two main parts:
- **ExeFs** → `code.bin` (executable code, may contain static strings to translate)
- **RomFs** → game assets, including:
  - `.ctpk`: visual assets/textures
  - `.rtz`: scenes (mini-executables containing dialogue/menus/text)

The general pipeline is: **extract** the ROM → **analyze** the code (IDA) and/or the `.rtz` files → **translate** the strings → **patch** → **rebuild** the ROM.

## General requirements

- A `.cia` or decrypted `.3ds` image of the game (not provided here)
- [ctrtool](https://github.com/3DSGuy/Project_CTR/releases/tag/ctrtool-v1.2.1)
- [3dstool](https://github.com/dnasdw/3dstool)
- [makerom](https://github.com/3DSGuy/Project_CTR/releases/tag/makerom-v0.18.4)
- IDA Hex-Rays (recommended) with the [3ds_ida](https://github.com/kynex7510/3ds_ida) plugin for `code.bin` analysis

See [Guides/ROM_MANAGEMENT](Guides/ROM_MANAGEMENT) for the detailed commands.
