# Tools and requirements

| Tool | Version / source | Used for |
|---|---|---|
| a game image | `.cia`, or decrypted `.3ds` (not provided here) | the input |
| [Python](https://www.python.org/downloads/) 3 | | all scripts (standard library only) |
| [ctrtool](https://github.com/3DSGuy/Project_CTR/releases/tag/ctrtool-v1.2.1) | v1.2.1 | extract a `.cia` |
| [3dstool](https://github.com/dnasdw/3dstool) | | extract a `.3ds`, build the romfs (`-czt romfs`) |
| [makerom](https://github.com/3DSGuy/Project_CTR/releases/tag/makerom-v0.18.4) | v0.18.4 | build the final `.3ds` |
| [IDA Hex-Rays](https://hex-rays.com/ida-pro) | | only to re-export the pointers (`1_export_from_ida.py`) |
| [3ds_ida](https://github.com/kynex7510/3ds_ida) | plugin by `kynex7510` | sets up the `code.bin` sections in IDA from the exheader |
| [Kuriimu2](https://github.com/FanTranslatorsInternational/Kuriimu2) | | export and import `.ctpk` images |
| [Ollama](https://ollama.com/) + Docker | see `docker-compose.yaml` | optional, machine translation (`low_trad.py`) |
| [Citra](https://citra-emu.org/) | | test the result before a real console |

To just rebuild the game with the shipped translation you need Python, `ctrtool`, `3dstool` and `makerom`: [Build-your-first-patched-ROM](Build-your-first-patched-ROM). IDA is only needed to start on a new game: [Adapt-the-scripts-to-another-game](Adapt-the-scripts-to-another-game).

The tools are run from the working folder in the how-to guides, as `.\ctrtool.exe`, `.\3dstool.exe`, `.\makerom.exe`.
