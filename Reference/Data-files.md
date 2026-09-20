# Data files

Reference for the data files kept in the repository's `files/` and `pics/` folders, and the CSV formats read and written by the [scripts](Scripts). All CSV files use `;` as separator and UTF-8.

## Files in `files/`

| File | Produced by | Used by | Content |
|---|---|---|---|
| `rodata_pointers.csv` | `1_export_from_ida.py` | `3_extract_from_pointer.py` | pointers to the UTF-16 zone of `code.bin` (Stride to Victory, already cleaned) |
| `extracted_strings_updated_trad.csv` | `3` → `update_csv.py` → `low_trad.py` → manual review | `4_inject_from_file.py` | translated `code.bin` strings |
| `furigana_inplace.csv` | manual | `4_inject_from_file.py` | fixed-size `code.bin` strings |
| `output_all_updated_trad.csv` | `7` → `update_csv.py` → `low_trad.py` → manual review | `8_rtz_batch_inject.py` | translated `.rtz` strings |
| `RTZ.json` | manual | `7_rtz_batch_extract.py` | text table offset and status of each `.rtz` |
| `name_table.json` | manual | `update_csv.py` | Japanese card name → English card name |
| `cf_vanguard.rsf` | manual | `makerom` | build spec of the `.3ds` (`-rsf`) |

`pics/` holds the GIMP sources (`.xcf`) of the edited textures, named `<texture>_decompressed.ctpk.xcf`; a `_old` suffix marks a superseded version. See [Edit-textures-ctpk](Edit-textures-ctpk).

## rodata_pointers CSV

```csv
offset;value
0x8d3e3c;0xa45d84
0x8d3e40;0x949720
```

| Column | Meaning |
|---|---|
| `offset` | virtual address where the pointer is stored |
| `value` | virtual address it points to (inside the UTF-16 zone) |

The IDA export also appends a summary line that is not a data row; the reading script ignores it.

## extracted_strings CSV

Written by `3_extract_from_pointer.py`, read by `4_inject_from_file.py`. The `_updated` and `_trad` versions keep the same columns; only `extract` changes.

```csv
pointer_offsets;pointer_value;separators;extract
0x8D3E40;0x00949720;00 00;１
0xC291A0;0x00949774;00 00 00 00;Are you sure you want to return to†the title screen?
```

| Column | Meaning |
|---|---|
| `pointer_offsets` | virtual addresses of every pointer to this string, comma-separated |
| `pointer_value` | virtual address of the original string |
| `separators` | bytes that ended the string, as hex (`00 00`, `00 00 FF FF`, `(aucun)` for none), written back unchanged |
| `extract` | the text. `†` stands for a line break |

Each row is one string. If a string is shared by several pointers, they are all redirected together on injection.

## furigana_inplace CSV

Strings that are edited **in place** because they are not reachable by a listed pointer: they sit before the UTF-16 zone and are referenced by a literal pool (see [code-bin-patching-strategy](code-bin-patching-strategy#strings-that-cannot-be-moved)).

```csv
offset;size_u16;jp;en
0xca924;25;このミッションに<|挑戦|ちょうせん|>しますか？;Take on this mission?
```

| Column | Meaning |
|---|---|
| `offset` | **file** offset of the string in `code.bin` |
| `size_u16` | length of the original span, in UTF-16 units (2 bytes each) |
| `jp` | original text, kept for reference (used if `en` is empty) |
| `en` | translation |

The translation **must fit** in `size_u16` characters: it is padded with zeros if shorter and **truncated** (with a warning) if longer. `size_u16` counts the furigana tags of the original text too (`このミッションに<|挑戦|ちょうせん|>しますか？` is 25 units), so it is larger than the visible Japanese.

## output_all CSV

Written by `7_rtz_batch_extract.py`, read by `8_rtz_batch_inject.py`.

```csv
path;offset;bytes;extract
ai/000.bin;0x151B6;34 53 5F 00;Lake Maiden, Lien
```

| Column | Meaning |
|---|---|
| `path` | decompressed `.bin`, relative to the romfs root |
| `offset` | start of the text table in that file (copy of `RTZ.json`; identical on every row of a file) |
| `bytes` | the 4 prefix bytes of the string entry, to keep unchanged (see [RTZ-format](RTZ-format#text-table)) |
| `extract` | the text. A line break is written `\n` (backslash, n) |

Row order matters: it is the order of the strings in the file. Do not add, remove, or reorder rows unless you know how the scene uses them.

## RTZ.json

See [Extract-and-reinject-rtz-strings](Extract-and-reinject-rtz-strings#add-or-fix-a-file-in-rtzjson). The per-file content is rendered in [RTZ-file-status](RTZ-file-status).

## name_table.json

A flat object: Japanese card name (kanji or kana spelling) → English card name.

```json
{
  "エイドロイド ラメド": "Aid-roid, Lamedo",
  "救装天機 ラメド": "Aid-roid, Lamedo"
}
```

Several spellings can map to the same English name. The names must be the same in `code.bin` and in the `.rtz` files, which is why both CSV files go through `update_csv.py`.
