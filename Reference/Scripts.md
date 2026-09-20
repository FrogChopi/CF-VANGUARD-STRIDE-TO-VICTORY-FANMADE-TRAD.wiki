# Scripts

Reference for the scripts in `scripts/`. The scripts are the source of truth of the pipeline: when this page and a script disagree, the script wins.

Conventions:

- Unless a section says otherwise, the scripts read and write files **in the current folder**; run them from your working folder.
- Scripts `3`, `4` and `5` take **no path from the command line for their data**: file names and addresses are constants at the top of the file (edit them, see [Adapt-the-scripts-to-another-game](Adapt-the-scripts-to-another-game)).
- "Virtual address" is the address in the game's memory (code loaded at `0x100000`); "file offset" is the position in `code.bin`. See [code-bin-layout](code-bin-layout).
- Output messages are in French (or emoji-prefixed); `⚠` means a warning, `❌` an error.

| Script | Track | Runs in | One line |
|---|---|---|---|
| [`1_export_from_ida.py`](#1_export_from_idapy) | code.bin | IDA | list every value that looks like a pointer into the string zone |
| [`2_pad_data.py`](#2_pad_datapy) | code.bin | Python | insert the `.bss` area into `code.bin` |
| [`3_extract_from_pointer.py`](#3_extract_from_pointerpy) | code.bin | Python | extract the strings the pointers refer to |
| [`4_inject_from_file.py`](#4_inject_from_filepy) | code.bin | Python | write the strings back and repoint |
| [`5_patch_exheader.py`](#5_patch_exheaderpy) | code.bin | Python | fix the exheader for the new `code.bin` |
| [`6_decompress_all_rtz.py`](#6_decompress_all_rtzpy) | rtz | Python | `.rtz` → `.bin` |
| [`7_rtz_batch_extract.py`](#7_rtz_batch_extractpy) | rtz | Python | extract the text of the `.bin` to a CSV |
| [`8_rtz_batch_inject.py`](#8_rtz_batch_injectpy) | rtz | Python | write the CSV text back to the `.bin` |
| [`9_recompress_all_rtz.py`](#9_recompress_all_rtzpy) | rtz | Python | `.bin` → `.rtz` |
| [`ctpk_batch_extract.py`](#ctpk_batch_extractpy) | ctpk | Python | `.ctpk` ↔ `_decompressed.ctpk` |
| [`ctpk_batch_recompress.py`](#ctpk_batch_recompresspy) | ctpk | Python | `_decompressed.ctpk` → `.ctpk` |
| [`update_csv.py`](#update_csvpy) | both | Python | replace card names from `name_table.json` |
| [`low_trad.py`](#low_tradpy) | both | Python | machine-translate the remaining Japanese with Ollama |

How they chain: [Rebuild-the-ROM](Rebuild-the-ROM). File formats of the CSV: [Data-files](Data-files).

---

## `1_export_from_ida.py`

Lists every 4-byte value in the program whose value falls in the string zone. Run it **inside IDA** (`File > Script file...`), on the analysed `code.bin`.

| | |
|---|---|
| Constants | `START = 0x0949720`, `END = 0x0B51CD0` (virtual addresses of the UTF-16 zone) |
| Reads | the IDA database (all segments, 4-byte steps) |
| Writes | `rodata_pointers.csv` in IDA's current folder |

Output: header `offset;value`, one `0x..;0x..` row per match (lowercase hex, sorted), and a last line `✅ N pointeurs trouvés vers la plage.` which is not a data row (script 3 ignores it). Some matches are not real pointers, see [Find-and-validate-strings-in-code-bin](Find-and-validate-strings-in-code-bin#validate-the-pointers).

## `2_pad_data.py`

Inserts zero bytes right after the `.data` section, so that `.bss` physically exists in the file.

```text
python scripts/2_pad_data.py <code.bin> <data_offset> <data_size> <bss_size> <out.bin>
```

| Argument | Meaning |
|---|---|
| `data_offset` | **file** offset of `.data` (`0xB1F000` for Stride to Victory = `0xC1F000 - 0x100000`) |
| `data_size` | `.data` size from the exheader (`0x1BBF78`) |
| `bss_size` | `.bss` size from the exheader (`0x1E16FC`) |

Numbers accept `0x` hex. The output is `full_padded.bin` in the walkthrough. Why: [code-bin-patching-strategy](code-bin-patching-strategy).

## `3_extract_from_pointer.py`

Reads the pointer list and extracts every string that a pointer designates.

| Constant | Stride to Victory value | Role |
|---|---|---|
| `BASE_ADDR` | `0x100000` | load address of `code.bin` |
| `PATCH_START` / `PATCH_END` | `0x949720` / `0xB51CD0` | virtual bounds of the UTF-16 zone |
| `SEP_BYTES` | `{00 00, FF FF}` | 2-byte separators that end a string |
| `BIN_PATH` | `full_padded.bin` | padded code |
| `CSV_INPUT` | `rodata_pointers.csv` | pointer list |
| `OUTPUT_CSV` | `extracted_strings.csv` | result |

Behaviour:

- Pointers with the same target are grouped on one row (`pointer_offsets` is a comma-separated list).
- A target is kept as a "normal" string when the 2 bytes before it are a separator and its first character is printable. A string ends where the next normal string starts (the last one, at `PATCH_END`).
- Pointers that fail the separator test are recovered as **tail-shared strings** when they fall inside another string: the shared tail becomes its own row. Pointers that are neither are counted as orphans and dropped. The summary line reports the three counts.
- The trailing separators of each string are removed from the text and saved in `separators`.
- Line breaks in the text are written `†`.
- Rows are sorted by `pointer_value`.

Output format: [Data-files](Data-files#extracted_strings-csv).

## `4_inject_from_file.py`

Writes the translated strings into `code.bin`. Two mechanisms, applied in this order (rationale: [code-bin-patching-strategy](code-bin-patching-strategy)):

**1. In place** (`INPLACE_CSV`, optional). For each row of `furigana_inplace.csv`, the exact original span (`size_u16` UTF-16 units at `offset`) is overwritten with the `en` text, completed with `0x0000`. If `en` is empty the `jp` text is rewritten. If the text is longer than the span it is **truncated**, with a `⚠` warning. If the file does not exist this step is skipped.

**2. Appended** (`POINTER_CSV`). For each row, in order, a block is added at the end of the file and every pointer of the row is redirected to it:

```text
[ length : 4 bytes LE, in UTF-16 units ][ text, UTF-16LE ][ separators ]
                                          ^ new pointer target
```

`†` is turned back into a line break, and `separators` is decoded from hex (`(aucun)` means none). Pointers are patched at file offset `pointer_offset - BASE_ADDR`.

| Constant | Value | Role |
|---|---|---|
| `BASE_ADDR` | `0x0100000` | load address |
| `INPUT_BIN` | `full_padded.bin` | padded code |
| `POINTER_CSV` | `extracted_strings_updated_trad.csv` | strings to inject |
| `INPLACE_CSV` | `furigana_inplace.csv` | fixed-size strings |
| `OUTPUT_BIN` | `full_patched.bin` | result |
| `MAX_CHAINES` | `13988` | rows beyond this count are ignored, with a warning; lower it to bisect bad pointers |

The script prints one line per pointer and per string.

## `5_patch_exheader.py`

Adapts the exheader to the patched `code.bin`.

```text
python scripts/5_patch_exheader.py <exheader.bin> <full_padded.bin> <full_patched.bin>
```

It computes `delta = size(full_patched) - size(full_padded)`, then writes into a copy of the exheader:

| Offset | Value |
|---|---|
| `0x00` | size of `full_patched.bin`, rounded up to `0x1000` |
| `0x08` | `0` (the `.bss` is now part of the file) |
| `0x0C` | `(.data + .bss + delta)` rounded up to `0x1000` |
| `0x34` | the same data size, in `0x1000`-byte pages |

`.data + .bss` is hard-coded (`0x001BBF78 + 0x001E16FC`, Stride to Victory). The result is written next to the input with `.bin` replaced by `_patched.bin` (`modified\exheader.bin` → `modified\exheader_patched.bin`); the path must therefore not contain another `.bin`.

## `6_decompress_all_rtz.py`

```text
python scripts/6_decompress_all_rtz.py <folder | file.rtz>
```

Decompresses `.rtz` files (recursively, for a folder; `.RTZ` too). Each `xxx.rtz` produces `xxx.bin` in the same folder. The `.rtz` is left as is. A warning is printed if the decompressed size differs from the size stored in the header. Format: [RTZ-format](RTZ-format#container).

## `7_rtz_batch_extract.py`

```text
python scripts/7_rtz_batch_extract.py <RTZ.json> <romfs_root>
```

For each entry of `RTZ.json` finds the matching `.bin`, seeks to `offset`, and reads text entries until the terminator (see [RTZ-format](RTZ-format#text-table)). Writes `output_all.csv` in the current folder, UTF-8 with BOM.

Text is altered on extraction: line breaks become the two characters `\n`, and `;` becomes `,`. The `;` change is not reversible.

Files listed in `RTZ.json` but missing on disk are reported and skipped.

## `8_rtz_batch_inject.py`

```text
python scripts/8_rtz_batch_inject.py <output_all.csv> <romfs_root>
```

Groups the CSV rows by file (the start offset is taken from the first row of the file). For each `.bin`, keeps the bytes before the offset and rebuilds the text table from the rows: `prefix (4 bytes) + length (1 byte) + UTF-16LE text`, then the terminator `FF FF FF FF 00`. **Anything that followed the old table is dropped.** `\n` is turned back into a line break. Text longer than 255 characters is cut with a warning.

Only the 4th column is read as text: a `;` in the translation cuts it. The file is rewritten in place; running the script again on the same CSV gives the same result.

## `9_recompress_all_rtz.py`

```text
python scripts/9_recompress_all_rtz.py <folder | file.bin>
```

Compresses **every** `.bin` found under the folder into an `.rtz` with the same name (`xxx.bin` → `xxx.rtz`, overwriting the existing `.rtz`): 4-byte size then gzip level 9. The `.bin` files are not removed, and a following `3dstool` romfs build packs them too.

## `ctpk_batch_extract.py`

```text
python scripts/ctpk_batch_extract.py <folder> [--recompress]
```

Without the flag: decompresses every `xxx.ctpk` of the folder (recursively) to `xxx_decompressed.ctpk`, skipping files that already have `_decompressed` in the name. With `--recompress`: rebuilds each `xxx.ctpk` from its `xxx_decompressed.ctpk`. Format: [CTPK-format](CTPK-format#container).

## `ctpk_batch_recompress.py`

```text
python scripts/ctpk_batch_recompress.py [folder]
```

Same as `ctpk_batch_extract.py --recompress`; the folder defaults to the current one.

## `update_csv.py`

```text
python scripts/update_csv.py <name_table.json> <input.csv> <output.csv> [--column extract]
```

Replaces the text of a row by the English card name when the row is a card name known by `name_table.json`. Both the Japanese spelling and the reading are tried. Before comparing, the text is normalised: Unicode NFKC, quotes and all spaces removed, small kana made large, katakana turned into hiragana, dashes unified, and furigana tags reduced to either their kanji or their kana part. Prints the number of replaced rows.

Works on any `;`-separated CSV with an `extract` column (or the column given by `--column`), for both `extracted_strings.csv` and `output_all.csv`. The output is written back without CSV quoting.

## `low_trad.py`

```text
python scripts/low_trad.py <input.csv> <output.csv> [options]
```

Translates, with a local Ollama server, the rows whose text still contains Japanese. Workflow: [Translate-with-a-local-LLM](Translate-with-a-local-LLM).

| Option | Default | |
|---|---|---|
| `--column` | `extract` | column to translate |
| `--model` | `qwen2.5:7b` | Ollama model |
| `--cache` | `low_trad_cache.json` | JSON cache of translations |
| `--limit` | `0` (all) | translate at most N rows (test) |
| `--num-ctx` | `512` | Ollama context size |
| `--num-predict` | `128` | max output tokens (raised for long inputs) |
| `--dry-run` | off | count the rows to translate, call nothing |

Behaviour:

- Server: `http://localhost:11434`. The script exits if Ollama is not reachable.
- Rows are processed in order and flushed every 5 rows. If `output.csv` exists and is not empty, the run **resumes** after the rows it already contains.
- Source cleanup: line breaks (`\n`, `†`) are turned into spaces before translation, furigana is reduced to kanji.
- Protected tokens are not sent to the model: see [Translation-conventions](Translation-conventions#placeholders-protected-by-the-scripts).
- Around `*xxxx*` / `＊xxxx＊` a space is added if missing.
- Output is word-wrapped by inserting `†` after about 35 characters (colour codes `{$...}` and `@xx` tokens do not count); no line break is put in the middle of a word.
- A response is rejected (and retried up to 5 times, then the row is left untranslated and counted as a failure) when it is empty, much longer than the source, or mostly CJK.
