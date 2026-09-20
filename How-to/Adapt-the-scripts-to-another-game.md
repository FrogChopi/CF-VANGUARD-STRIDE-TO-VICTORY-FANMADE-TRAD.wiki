# Adapt the scripts to another game

The scripts target **Stride to Victory**, but the engine is shared by other FuRyu 3DS games (Ride to Victory, Lock on Victory, both Future Card Buddyfight games). This guide lists what to change to run the pipeline on one of them.

Before you start, extract the game ([Extract-the-ROM](Extract-the-ROM)) and read [Project-architecture](Project-architecture).

## 1. Locate the strings

Follow [Find and validate the strings of code.bin](Find-and-validate-strings-in-code-bin). Buddyfight was checked and has the same layout, so the same search patterns work.

You end this step with: the virtual start and end of the UTF-16 zone, and a validated `rodata_pointers.csv`.

## 2. Change the constants

Everything below is hard-coded in the scripts, there is no configuration file.

| Script | Constant | Set it to |
|---|---|---|
| `1_export_from_ida.py` | `START`, `END` | virtual start / end of the UTF-16 zone |
| `3_extract_from_pointer.py` | `PATCH_START`, `PATCH_END` | the same two values |
| `3_extract_from_pointer.py` | `BASE_ADDR` | keep `0x100000` on 3DS |
| `4_inject_from_file.py` | `MAX_CHAINES` | number of rows to inject (during validation) or more than the row count (`13988` for Stride to Victory) |
| `4_inject_from_file.py` | `POINTER_CSV`, `INPLACE_CSV` | your CSV files |
| `5_patch_exheader.py` | `0x001BBF78 + 0x001E16FC` in `base_data_size` | the `.data` size + `.bss` size of **your** exheader |

`5_patch_exheader.py` is the easiest one to forget: with the Stride to Victory sizes left in, the exheader of another game is patched with wrong values and the game does not boot.

The arguments of `2_pad_data.py` are given on the command line: `.data` file offset, `.data` size and `.bss` size from your exheader.

## 3. Handle the scenes

Build your own `RTZ.json`: [Extract-and-reinject-rtz-strings](Extract-and-reinject-rtz-strings#add-or-fix-a-file-in-rtzjson). The `.rtz` structure is the same in the games checked, but the text offsets differ per file and per game.

## 4. Card names

`name_table.json` is specific to the game's card list. Build one for yours or skip `update_csv.py`.

## Check the result

Follow the validation loop of [Find-and-validate-strings-in-code-bin](Find-and-validate-strings-in-code-bin#validate-the-pointers) with the unmodified strings, and only then start translating.
