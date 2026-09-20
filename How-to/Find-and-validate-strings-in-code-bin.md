# Find and validate the strings of `code.bin`

Locate the static UTF-16 strings in `code.bin`, export the pointers that reference them, extract the strings to a CSV, and check that the pointers are all real. Do this once per game. For Stride to Victory the result is already in the repository (`files/rodata_pointers.csv`), see [Data-files](Data-files).

Prerequisites: an extracted game ([Extract-the-ROM](Extract-the-ROM)) and, for the pointer export, IDA Hex-Rays with the [3ds_ida plugin](https://github.com/kynex7510/3ds_ida). The plugin sets up the `code.bin` sections from the exheader for you. Background on the whole approach: [code-bin-patching-strategy](code-bin-patching-strategy).

## 1. Find the UTF-16 zone

Open `code.bin` in IDA and look at the `.rodata` section. FuRyu games keep the strings in one contiguous UTF-16 zone, and Stride to Victory and Buddyfight share the same layout (see [code-bin-layout](code-bin-layout)).

**Start of the zone.** The zone begins with full-width digits in UTF-16: search each of these byte patterns (little-endian) individually:

`0000FF11`, `0000FF12`, `0000FF13`, `0000FF14`, `0000FF15`, `0000FF16`, `0000FF17`, `0000FF18`, `0000FF19`

If at least 2 or 3 of them are found aligned one after the other, you have the start.

**End of the zone.** Search patterns such as:

`5000720069006E0074007D00`, `49006E00540065006C007500670075007D00`, `49006E004800650062007200650077007D00`

that is, text like `InCJKCompatibility}`, `InHebrew}`, `InTelugu}`.

Note the start and end as **virtual addresses** (what IDA shows). For Stride to Victory: `0x0949720` to `0x0B51CD0`.

## 2. Export the pointers

Edit `START` and `END` at the top of `scripts/1_export_from_ida.py` with your virtual addresses, then run the script from IDA (`File > Script file...`). It scans every segment for 4-byte values that fall in `[START, END)` and writes `rodata_pointers.csv` in IDA's current folder.

Not every listed value is a real pointer: some are numbers that happen to look like one ("impostors"). Step 4 removes them.

## 3. Pad `code.bin` and extract the strings

Pad the file (`.data` offset, size and `.bss` size come from the exheader, see [Extract-the-ROM](Extract-the-ROM#read-the-section-addresses); the offset is a **file** offset):

```powershell
python scripts/2_pad_data.py extract\exefs\code.bin 0xB1F000 0x1BBF78 0x1E16FC full_padded.bin
```

Set the constants at the top of `scripts/3_extract_from_pointer.py` (`BASE_ADDR`, `PATCH_START`, `PATCH_END`, `BIN_PATH`, `CSV_INPUT`, `OUTPUT_CSV`, see [Scripts](Scripts#3_extract_from_pointerpy)) and run it from the folder that holds `full_padded.bin` and `rodata_pointers.csv`:

```powershell
python scripts/3_extract_from_pointer.py
```

You get `extracted_strings.csv`, something like:

```csv
pointer_offsets;pointer_value;separators;extract
0x8D3E40;0x00949720;00 00;１
0x8D3E44;0x00949724;00 00;２
0x8D3E48;0x00949728;00 00;３
0x8D3E54;0x0094972C;00 00;６
0x2150B4;0x00949730;00 00 FF FF;<|読|よ|>み<|込|こ|>みに<|失敗|しっぱい|>しました
0xC291A0;0x00949774;00 00 00 00;タイトル<|画面|がめん|>に<|戻|もど|>りますが†よろしいですか？
```

If the strings look like readable Japanese in that order, the extraction is good. Column meanings: [Data-files](Data-files#extracted_strings-csv).

## Validate the pointers

The extracted list still contains impostor pointers. There is no automatic test: you rebuild the game with the strings written back **unchanged**, and check that it boots. Bisect until it does.

1. In `scripts/4_inject_from_file.py`, set `POINTER_CSV` to `extracted_strings.csv`. Set `MAX_CHAINES` to the number of rows to inject. Make sure `furigana_inplace.csv` is not next to the script (the in-place step is skipped when the file does not exist).
2. Run the injection and patch the exheader:

   ```powershell
   python scripts/4_inject_from_file.py
   python scripts/5_patch_exheader.py .\modified\exheader.bin .\full_padded.bin .\full_patched.bin
   ```

3. Build the game:

   ```powershell
   .\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code full_patched.bin -exheader modified\exheader_patched.bin -romfs romfs.bin -rsf cf_vanguard.rsf
   ```

4. Run it in Citra (before trying a real console) and wait for the main menu. The loading happens in two phases.
   - It reaches the menu: all the injected pointers are valid. Raise `MAX_CHAINES`.
   - It crashes or never loads: at least one injected pointer is wrong. Lower `MAX_CHAINES` to find the first bad row, delete that row from `extracted_strings.csv`, and start again.

Repeat until every row is injected and the game still boots.

One case is noted in a comment of `4_inject_from_file.py`: the record `Gunnergear Dracokid` has two pointers to the same string (`0xD46B2C` and `0xD46B30`). One is enough for the display; the other seems to be an internal key (search or sort), so it was left on the original Japanese text. The corresponding `SKIP_POINTER_OFFSETS` is commented out in the script and not applied.

## Next

Translate the CSV: [Translate-with-a-local-LLM](Translate-with-a-local-LLM), following [Translation-conventions](Translation-conventions).
