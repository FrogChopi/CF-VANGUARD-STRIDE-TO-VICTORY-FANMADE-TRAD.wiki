# RTZ format

Reference for `.rtz` files, the scenes of the `romfs` (dialogue, menus, text). An `.rtz` is a compressed mini-executable. Explanations and open questions: [RTZ-scenes](RTZ-scenes). Tools: [Scripts](Scripts). Status of each file: [RTZ-file-status](RTZ-file-status).

## Container

```text
offset 0  : uint32 LE   size of the decompressed data
offset 4  : gzip stream (compression level 9 when rebuilt)
```

`6_decompress_all_rtz.py` produces the decompressed `.bin`, `9_recompress_all_rtz.py` rebuilds the `.rtz`. `.ctpk` files use the same container: [CTPK-format](CTPK-format#container).

## Decompressed content

Three parts, in this order:

1. a **header** that contains the original files used to generate the scene
2. a **code block**
3. the **structured data**: usually preceded by the name of the linked `.orb` file, then a few bytes, then the text table

The text table starts at the `offset` given for the file in `RTZ.json` ([Data-files](Data-files#rtzjson)).

## Text table

A sequence of entries, ended by a terminator.

```text
entry      :  P0 P1 P2 P3  LL  <LL UTF-16LE characters>
terminator :  FF FF FF FF 00
```

| Field | Size | Meaning |
|---|---|---|
| `P0`–`P3` | 4 bytes | prefix, kept as is by the scripts (`bytes` column of the CSV) |
| `LL` | 1 byte | number of UTF-16 characters that follow: at most 255 |
| text | `2 × LL` bytes | UTF-16LE text, with its line breaks |

`7_rtz_batch_extract.py` reads entries until it meets the terminator; `8_rtz_batch_inject.py` rebuilds the table, so the strings can change length (with the limit of 255 characters) and the `.bin` is truncated after the new terminator.

## Text conventions in the scripts

- a line break in the CSV is the two characters `\n`
- `;` is replaced by `,` on extraction
- placeholders and colour codes: [Translation-conventions](Translation-conventions)

## Special case: `ai/`

The `ai/*.rtz` files hold UTF-8 Japanese text **before** their UTF-16 section.
