# `code.bin` layout

Memory and file layout of the ExeFs `code.bin` of Stride to Victory. Buddyfight was checked and has the same architecture. How these values are used: [code-bin-patching-strategy](code-bin-patching-strategy).

## Sections

| Section | Permission | In the file |
|---|---|---|
| `.text` | `r-x` | yes |
| `.rodata` | `r-x` | yes |
| `.data` | `rw-` | yes |
| `.bss` | `rw-` | **no**: allocated after `.data` when the game starts, its size is defined in the [exheader](https://www.3dbrew.org/wiki/NCCH/Extended_Header) |

## Addresses

`code.bin` is loaded in memory at `0x100000`, so:

```text
file offset = virtual address - 0x100000
```

A pointer to `0x949720` designates the byte at file offset `0x849720`. The scripts take **virtual** addresses for pointers and zone bounds (`PATCH_START`, `PATCH_END`, `pointer_offsets`) and **file** offsets where they say so (`2_pad_data.py`, `furigana_inplace.csv`), see [Scripts](Scripts).

| Region | Virtual address | File offset | Size |
|---|---|---|---|
| `.text` | `0x00100000` | `0x000000` | `0x007D22D4` |
| padding | | `0x7D22D4` – `0x7D3000` | |
| `.rodata` | `0x008D3000` | `0x7D3000` | `0x0034BF6C` |
| UTF-16 zone (to translate) | `0x0949720` – `0x0B51CD0` | `0x849720` – `0xA51CD0` | |
| padding | | `0xB1EF6C` – `0xB1F000` | |
| `.data` | `0x00C1F000` | `0xB1F000` | `0x001BBF78` |
| `.bss` | after `.data` | none | `0x001E16FC` |

The section addresses and sizes are the values printed by `ctrtool` ([Extract-the-ROM](Extract-the-ROM#read-the-section-addresses)); the zone bounds are `START`/`END` in `1_export_from_ida.py` and `PATCH_START`/`PATCH_END` in `3_extract_from_pointer.py`.

The UTF-16 zone is inside `.rodata`. Some strings are also found **before** it (see `furigana_inplace.csv`, [Data-files](Data-files#furigana_inplace-csv)).

## Recognising the UTF-16 zone

- It starts with full-width digits, UTF-16LE `0000FF11` … `0000FF19` (`１`…`９`), at least two or three aligned.
- It ends with regex-like property names such as `InCJKCompatibility}`, `InHebrew}`, `InTelugu}`, for instance the bytes `5000720069006E0074007D00`, `49006E00540065006C007500670075007D00`, `49006E004800650062007200650077007D00`.

Procedure: [Find-and-validate-strings-in-code-bin](Find-and-validate-strings-in-code-bin).

## String record

Strings are UTF-16LE, followed by a 2-byte separator (`00 00` or `FF FF`, sometimes several in a row). The strings that `4_inject_from_file.py` appends have a 4-byte little-endian length (in UTF-16 units) in front, and the pointer aims just after it.
