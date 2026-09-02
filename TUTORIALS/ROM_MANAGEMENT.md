## REQUIREMENTS

- You need a `.cia` or decrypted version of `.3ds`
- [ctrtool](https://github.com/3DSGuy/Project_CTR/releases/tag/ctrtool-v1.2.1)
- [3dstool](https://github.com/dnasdw/3dstool)
- [makerom](https://github.com/3DSGuy/Project_CTR/releases/tag/makerom-v0.18.4)

## EXTRACT THE GAME CONTENT
- create folder `extract`
- `.\ctrtool.exe --contents=extracted .\cf_vanguard_g_stv.cia`
- `.\ctrtool.exe --romfs=extract/romfs.bin --exefs=extract/exefs.bin extracted.0000.00000000`
- `.\ctrtool.exe --exheader extract/exheader.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode cf_vanguard_g_stv.cia`
- `.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin cf_vanguard_g_stv.cia`
- duplicate extract folder to modified

## REBUILD THE GAME
- `.\3dstool.exe -cvtf exefs modified/exefs.bin --exefs-dir modified/exefs --compress --header modified/exheader.bin`
- `.\3dstool.exe -czt romfs --romfs-dir .\modified\romfs -f romfs_patched.bin`
- `.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code test_from_ida\code_patched.bin -exheader modified\exheader.bin -romfs romfs_patched.bin -rsf modified\cf_vanguard.rsf`