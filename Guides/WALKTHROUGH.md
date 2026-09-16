# WALKTHROUGH

## GET FILES 

First you need a `cf_vanguard.cia` not my problem how you get it :3

```bash
####### Extract data
# create output folder
mkdir extract
# unpack exefs
.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode .\cf_vanguard.cia
```

## in full 3dstool

if you have just the 3ds decrypted

```bash
mkdir extract
.\3dstool.exe -x -t cci -f '..\CardFight!! Vanguard G - Stride to Victory!! (Japan).3ds' -0 extract.cxi
.\3dstool.exe -x -t cxi -f extract.cxi --header extract/header.bin --exh extract/exheader.bin --exefs extract/exefs.bin --romfs extract/romfs.bin
.\3dstool.exe -xu -t exefs -f extract/exefs.bin --decompresscode --exefs-dir extract/exefs
.\3dstool.exe -xu -t romfs -f extract/romfs.bin --romfs-dir extract/romfs
```

- `exefs` contain game executable `code.bin` + `banner.bin`
- `romfs` contain all game files/assets '.ctpk' are visual assets, '.rtz' are scene ( mini executable )
- **NOW BEFORE CONTINUE** do a copy of extract, you thx me later.

## EXTRACT DATA
- Now you need `a lot of patience, a strong coffee machine and trully solid knowledge in reverse engeenering` or 
`just a good tool to do the work at your place ( like IDA Hex-Rays )`, if you use it add [this plugin](https://github.com/kynex7510/3ds_ida)
you need to explore the `code.bin` and detect the "borns"
in the case of cfv stv!! the borns are `0x0949720` => `0x0B51CD0` ( if you curious watch the corresponding offset, the format is the same for other FuRyu 3DS card games )
- When you get it run `scripts/1_export_from_ida.py` in IDA Hex-Rays ( congrat you get your raw list of pointers ! ) all pointers are present in the file but someone are impostors !

```bash
# When you've extracted exefs you get something like this :
## Name:                   vanguard
## Flags:                  01 [compressed]
## Remaster version:       0000
## Code text address:      0x00100000
## Code text size:         0x007D22D4
## Code text max pages:    0x000007D3 (0x007D3000)
## Code ro address:        0x008D3000
## Code ro size:           0x0034BF6C
## Code ro max pages:      0x0000034C (0x0034C000)
## => Code data address:      0x00C1F000
## => Code data size:         0x001BBF78
## Code data max pages:    0x000001B
## => Code bss size:          0x001E16FC
python scripts/2_pad_data.py extract\exefs\code.bin <.data offset> <.data size> <.bss size> full_padded.bin
## Now you have your file => full_padded.bin this is where the magic operate
python scripts/3_extract_from_pointer.py
## Now you get a list of all string loaded by the game, the script do a pretreatment to reject pointer there didn't point to the begining of a string
python scripts/4_inject_from_file.py
python scripts/5_patch_exheader.py .\modified\exheader.bin .\full_padded.bin .\full_patched.bin
.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code .\full_patched.bin -exheader modified\exheader_patched.bin -romfs modified\romfs.bin -rsf .\cf_vanguard.rsf
```
- Now the fun ( no ) part you need to clean the list :) for this we just compile the game with extracted string withouth modif and you remove suspect pointer while the game crash :)
- If your here for cfv stv your lucky the `rodata_pointers.csv` as already majority clean :)
- Now you just need to trad `extracted_strings.csv` manually or using 4_trad_and_padd.py gl hf :)

```bash
python .\scripts\6_decompress_all_rtz.py .\modified\romfs\
python .\scripts\7_rtz_batch_extract.py .\RTZ.json .\modified\romfs\
python .\scripts\8_rtz_batch_inject.py .\output_all.csv .\modified\romfs\
python .\scripts\9_recompress_all_rtz.py .\modified\romfs\
.\3dstool.exe -czt romfs --romfs-dir .\modified\romfs -f romfs_patched.bin
.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code .\full_patched.bin -exheader modified\exheader_patched.bin -romfs romfs_patched.bin -rsf .\cf_vanguard.rsf
```

## EXTRACT CTPK ( pics )

```bash
Use kuriimu GUI
python .\scripts\ctpk_batch_extract.py .\modified\romfs\
mkdir ctpk_extracted
Kuriimu2.exe
Tools > Batch Extractor > select CTPK plugin > Sub Directories > Enter .\modified\romfs\ > Enter ctpk_extracted
The tool probably crash if you give him than 1 folder at the end kill it if necessary
```

## STANDARD REBUILD
```bash
# remplace les noms de carte du code.bin
python .\scripts\update_csv.py .\name_table.json .\extracted_strings.csv  .\extracted_strings_updated.csv
# remplace les noms de carte des .rtz
python .\scripts\update_csv.py .\name_table.json .\output_all.csv  .\output_all_updated.csv
# repack all .ctpk
python .\scripts\ctpk_batch_recompress.py .\modified\romfs\
# inject le contenu du fichier dans les .bin ( .rtz decompressé )
python .\scripts\8_rtz_batch_inject.py .\output_all_updated_trad.csv .\modified\romfs\
# remcompress les .rtz
python .\scripts\9_recompress_all_rtz.py .\modified\romfs\
# inject les modifs dans code.bin
python .\scripts\4_inject_from_file.py
# patch le exheader en focntion des modif de code.bin
python scripts/5_patch_exheader.py .\modified\exheader.bin .\full_padded.bin .\full_patched.bin
# rebuild le romfs
.\3dstool.exe -czt romfs --romfs-dir .\modified\romfs -f romfs_patched.bin
# rebuild le jeu
.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code .\full_patched.bin -exheader modified\exheader_patched.bin -romfs romfs_patched.bin -rsf .\cf_vanguard.rsf
```