# Rebuild the ROM

Produce a bootable `.3ds` from the `modified/` folder and the translation CSV files. This is the standard rebuild, run it after any change to the translation, the textures, or both.

Assumes an extracted game and a padded `code.bin` (`full_padded.bin`): see [Extract-the-ROM](Extract-the-ROM) and [Build-your-first-patched-ROM](Build-your-first-patched-ROM). Run everything from your working folder.

## Full rebuild

```powershell
# 1. replace card names in the code.bin strings
python .\scripts\update_csv.py .\name_table.json .\extracted_strings.csv .\extracted_strings_updated.csv
# 2. replace card names in the .rtz strings
python .\scripts\update_csv.py .\name_table.json .\output_all.csv .\output_all_updated.csv
```

Steps 1 and 2 are only needed when `name_table.json` or the source CSV changed. The two `*_updated_trad.csv` files used below are the result of these steps followed by the machine translation and your manual review: see [Translate-with-a-local-LLM](Translate-with-a-local-LLM).

```powershell
# 3. repack every .ctpk (skip if you did not touch any texture)
python .\scripts\ctpk_batch_recompress.py .\modified\romfs\
# 4. inject the strings into the decompressed .rtz (.bin)
python .\scripts\8_rtz_batch_inject.py .\output_all_updated_trad.csv .\modified\romfs\
# 5. recompress the .rtz
python .\scripts\9_recompress_all_rtz.py .\modified\romfs\
# 6. rebuild the romfs
.\3dstool.exe -czt romfs --romfs-dir .\modified\romfs -f romfs_patched.bin
# 7. inject the strings into code.bin (reads extracted_strings_updated_trad.csv + furigana_inplace.csv)
python .\scripts\4_inject_from_file.py
# 8. patch the exheader to match the new code.bin size
python .\scripts\5_patch_exheader.py .\modified\exheader.bin .\full_padded.bin .\full_patched.bin
# 9. build the game
.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code .\full_patched.bin -exheader modified\exheader_patched.bin -romfs romfs_patched.bin -rsf .\cf_vanguard.rsf
```

Step 4 needs the `.rtz` to be decompressed first (`6_decompress_all_rtz.py`, done once, see [Extract-and-reinject-rtz-strings](Extract-and-reinject-rtz-strings)).

## Partial rebuilds

| You changed | Redo |
|---|---|
| only `extracted_strings_updated_trad.csv` or `furigana_inplace.csv` | steps 7, 8, 9 |
| only `output_all_updated_trad.csv` | steps 4, 5, 6, 9 |
| only a texture | step 3 (`ctpk_batch_recompress.py`), 6, 9 |

Always finish with step 9: `makerom` assembles the final image from the parts.

## Rebuild the exefs with 3dstool instead

The scripts feed `makerom` directly with the patched `code.bin` (`-code`). If you need a real `exefs.bin` instead, for example to rebuild with an unpatched `code.bin`, `3dstool` can pack one. This command comes from an earlier revision of this wiki and is not used by the scripts:

```powershell
.\3dstool.exe -cvtf exefs modified/exefs.bin --exefs-dir modified/exefs --compress --header modified/exheader.bin
```

## If the game does not boot

- Crash before the main menu: a pointer of `code.bin` is wrong, see [Validate the pointers](Find-and-validate-strings-in-code-bin#validate-the-pointers).
- Crash or loop in a given scene: see the status of the file in [RTZ-file-status](RTZ-file-status).
