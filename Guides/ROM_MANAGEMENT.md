> Ce guide couvre uniquement l'extraction/reconstruction de la ROM. Pour le pipeline complet de rétro-ingénierie (analyse IDA, détection des chaînes dans `code.bin`, traduction des `.rtz`), voir [Guides/WALKTHROUGH](WALKTHROUGH).

## REQUIREMENTS

- You need a `.cia` or decrypted version of `.3ds`
- [ctrtool](https://github.com/3DSGuy/Project_CTR/releases/tag/ctrtool-v1.2.1)
- [3dstool](https://github.com/dnasdw/3dstool)
- [makerom](https://github.com/3DSGuy/Project_CTR/releases/tag/makerom-v0.18.4)
- (optional, for `code.bin` analysis) IDA Hex-Rays + [3ds_ida plugin](https://github.com/kynex7510/3ds_ida)

## EXTRACT THE GAME CONTENT

Recommended: a single command extracts exheader, exefs and romfs at once, and decompresses the code section :

```bash
mkdir extract
.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode .\cf_vanguard_g_stv.cia
```

- `exefs` contains the game executable `code.bin` + `banner.bin`
- `romfs` contains all game files/assets : `.ctpk` are visual assets, `.rtz` are scenes (mini executables)
- **NOW BEFORE CONTINUE** duplicate the `extract` folder to `modified`, you'll thank yourself later.

<details>
<summary>Alternative: step-by-step commands (equivalent, if you need finer control)</summary>

- `.\ctrtool.exe --contents=extracted .\cf_vanguard_g_stv.cia`
- `.\ctrtool.exe --romfs=extract/romfs.bin --exefs=extract/exefs.bin extracted.0000.00000000`
- `.\ctrtool.exe --exheader extract/exheader.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode cf_vanguard_g_stv.cia`
- `.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin cf_vanguard_g_stv.cia`

</details>

## REBUILD THE GAME

- `.\3dstool.exe -cvtf exefs modified/exefs.bin --exefs-dir modified/exefs --compress --header modified/exheader.bin`
- `.\3dstool.exe -czt romfs --romfs-dir .\modified\romfs -f romfs_patched.bin`
- `.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code test_from_ida\code_patched.bin -exheader modified\exheader.bin -romfs romfs_patched.bin -rsf modified\cf_vanguard.rsf`

> Note : si tu as patché `code.bin` via le pipeline IDA (voir [WALKTHROUGH](WALKTHROUGH)), remplace `test_from_ida\code_patched.bin` par le `full_patched.bin` généré à cette étape, et `modified\exheader.bin` par `modified\exheader_patched.bin`.
