# Build your first patched ROM

In this tutorial you will turn a stock `cf_vanguard.cia` into a patched `.3ds` that carries the translated strings already stored in the repository, and boot it in Citra. Then you will change one string yourself and see the change in the game.

You do not need IDA or any reverse-engineering knowledge: the repository already ships the pointer list and the translated CSV files for **Cardfight!! Vanguard: Stride to Victory!!**. Everything is done with the scripts in `scripts/`.

Allow about 30 minutes. Each step ends with a **Check** so you know you can move on.

> This tutorial only teaches one path. For the reasoning behind it see [Project-architecture](Project-architecture); for every option of a command see [Scripts](Scripts); for other situations see the how-to guides listed on [Home](Home).

## What you need

- A `cf_vanguard.cia` of the game (not provided here)
- Python 3, and `ctrtool`, `3dstool`, `makerom`: see [Tools-and-requirements](Tools-and-requirements)
- [Citra](https://citra-emu.org/) to run the result
- A clone of this repository

## Step 1 - Prepare the working folder

Create a working folder. Put the three tools, your `.cia`, the repository's `scripts/` folder, and **the content of the repository's `files/` folder** directly inside it:

```text
work/
├── scripts/                        (copied from the repo)
├── ctrtool.exe  3dstool.exe  makerom.exe
├── cf_vanguard.cia
├── cf_vanguard.rsf                 ┐
├── RTZ.json                        │
├── name_table.json                 │ copied from the repo's files/
├── rodata_pointers.csv             │
├── extracted_strings_updated_trad.csv
├── furigana_inplace.csv            │
└── output_all_updated_trad.csv     ┘
```

The scripts read and write their files in the current folder, so run every command below from `work/`.

**Check:** `dir` in `work/` shows the files above.

## Step 2 - Extract the game

```powershell
mkdir extract
.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode .\cf_vanguard.cia
```

`ctrtool` prints the exheader information while it works. Look for these lines, you will meet the same numbers again in step 4:

```text
Code data address:      0x00C1F000
Code data size:         0x001BBF78
Code bss size:          0x001E16FC
```

Now make a copy: everything you patch goes into the copy, and `extract` stays your pristine reference.

```powershell
Copy-Item -Recurse extract modified
```

**Check:** `extract\exefs\code.bin` exists, and so do `extract\romfs\` and `extract\exheader.bin`.

## Step 3 - Pad `code.bin`

The patching method needs the `.bss` area to physically exist in the file (why: [code-bin-patching-strategy](code-bin-patching-strategy)). Insert it:

```powershell
python scripts/2_pad_data.py extract\exefs\code.bin 0xB1F000 0x1BBF78 0x1E16FC full_padded.bin
```

The three numbers are the `.data` offset **in the file** (`0xC1F000`, the address shown above, minus the load address `0x100000`), the `.data` size and the `.bss` size.

**Check:** the script prints `Paddé 1971964 octets après .data ...` (that is `0x1E16FC` in decimal) and `full_padded.bin` exists.

## Step 4 - Inject the translated strings into `code.bin`

```powershell
python scripts/4_inject_from_file.py
python scripts/5_patch_exheader.py .\modified\exheader.bin .\full_padded.bin .\full_patched.bin
```

The first command reads `full_padded.bin`, `extracted_strings_updated_trad.csv` and `furigana_inplace.csv`, and writes `full_patched.bin`. It prints one line per patched pointer, so expect a lot of output. The second command adjusts the exheader to the new file size and writes `modified\exheader_patched.bin`.

**Check:** `full_patched.bin` is bigger than `full_padded.bin`, and `modified\exheader_patched.bin` exists.

## Step 5 - Inject the translated scenes into the `.rtz` files

```powershell
python .\scripts\6_decompress_all_rtz.py .\modified\romfs\
python .\scripts\8_rtz_batch_inject.py .\output_all_updated_trad.csv .\modified\romfs\
python .\scripts\9_recompress_all_rtz.py .\modified\romfs\
```

In order: decompress every `.rtz` to a `.bin` next to it, rewrite the text of each `.bin` from the CSV, compress every `.bin` back to its `.rtz`.

**Check:** the last script ends with lots of `✔ Compressé → xxx.rtz` lines and no `❌`.

## Step 6 - Rebuild the romfs and the game

```powershell
.\3dstool.exe -czt romfs --romfs-dir .\modified\romfs -f romfs_patched.bin
.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code .\full_patched.bin -exheader modified\exheader_patched.bin -romfs romfs_patched.bin -rsf .\cf_vanguard.rsf
```

**Check:** `rebuild_vanguard_stv.3ds` exists.

## Step 7 - Boot it

Open `rebuild_vanguard_stv.3ds` in Citra and wait for the main menu (the loading happens in two phases, this is normal). The menu descriptions should now be in English.

If the game crashes before the menu, a pointer or the exheader is wrong: see [Validate the pointers](Find-and-validate-strings-in-code-bin#validate-the-pointers).

**Check:** you reach the main menu and the text is English.

## Step 8 - Change a string yourself

Open `extracted_strings_updated_trad.csv` in a text editor (keep the `;` separators and the `UTF-8` encoding). Near the top, find the row that contains `Input the password you acquired.` and add `[TEST] ` in front of the text in the last column. Save.

Only `code.bin` changed, so you only have to redo the code part of the build. Do not redo steps 2, 3 or 5:

```powershell
python scripts/4_inject_from_file.py
python scripts/5_patch_exheader.py .\modified\exheader.bin .\full_padded.bin .\full_patched.bin
.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code .\full_patched.bin -exheader modified\exheader_patched.bin -romfs romfs_patched.bin -rsf .\cf_vanguard.rsf
```

Reload the game in Citra: the description of the corresponding main-menu entry now starts with `[TEST]`.

**Check:** you see `[TEST]` in the game. Undo your edit and rebuild before going further.

## What you have learned

You ran the whole pipeline: extract, pad, inject, patch exheader, handle `.rtz`, rebuild. The two halves of the game are independent: `code.bin` (steps 3-4) and the `romfs` scenes (step 5), and you can redo one without the other.

## Where next

- Translate strings yourself: [Translate-with-a-local-LLM](Translate-with-a-local-LLM) and [Translation-conventions](Translation-conventions)
- Redo a build after a change: [Rebuild-the-ROM](Rebuild-the-ROM)
- Edit the images: [Edit-textures-ctpk](Edit-textures-ctpk)
- Start from scratch on another game: [Adapt-the-scripts-to-another-game](Adapt-the-scripts-to-another-game)
