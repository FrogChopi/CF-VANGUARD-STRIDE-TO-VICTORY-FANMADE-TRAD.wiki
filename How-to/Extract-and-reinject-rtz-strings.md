# Extract and reinject the `.rtz` strings

Get the text of the `.rtz` scenes into a CSV, and write the translated text back. Background: [RTZ-format](RTZ-format), [RTZ-scenes](RTZ-scenes).

Prerequisite: an extracted game with a `modified/` copy ([Extract-the-ROM](Extract-the-ROM)), and `RTZ.json` (in `files/`).

## Extract the text

1. Decompress every `.rtz` into a `.bin` next to it:

   ```powershell
   python .\scripts\6_decompress_all_rtz.py .\modified\romfs\
   ```

2. Export the text of every file listed in `RTZ.json`:

   ```powershell
   python .\scripts\7_rtz_batch_extract.py .\RTZ.json .\modified\romfs\
   ```

   This writes `output_all.csv` in the current folder: one row per string, with the file, the start offset of the text table, the 4-byte prefix of the string, and the text. See [Data-files](Data-files#output_all-csv).

## Reinject the translated text

1. Translate the last column of the CSV (see [Translate-with-a-local-LLM](Translate-with-a-local-LLM)). Keep the rows in the same order and leave the first three columns alone.
2. Write the strings into the `.bin` files, then compress them back:

   ```powershell
   python .\scripts\8_rtz_batch_inject.py .\output_all_updated_trad.csv .\modified\romfs\
   python .\scripts\9_recompress_all_rtz.py .\modified\romfs\
   ```

3. Rebuild the romfs and the game: [Rebuild-the-ROM](Rebuild-the-ROM).

Step 2 can be redone at will: `8_rtz_batch_inject.py` keeps everything before the text offset and rebuilds the text table, so running it twice on the same CSV gives the same file.

## Rules for the translated text

- Newlines are the two characters `\n` in this CSV (not `†`, which is the `code.bin` convention).
- Do not use `;` in the text: it is the column separator, and everything after a `;` is lost on reinjection. The extraction already turns the original `;` into `,`.
- A string holds at most 255 characters. Longer text is cut with a warning.
- Other conventions (tags, placeholders, card names): [Translation-conventions](Translation-conventions).

## Add or fix a file in `RTZ.json`

`RTZ.json` maps each `.rtz` to the offset where its text table starts in the decompressed `.bin`. Files that are not listed are ignored by the extraction.

```json
{
  "romfs": {
    "fe": [
      { "filename": "tuto_001.rtz", "offset": "0x1C1F", "desc": "OK" }
    ]
  }
}
```

- `romfs` holds one list per folder of the game's `romfs`.
- `filename` is the `.rtz` name; the script looks for the matching `.bin` (same name, `.bin` extension).
- `offset` is hexadecimal; `desc` is the status from [RTZ-file-status](RTZ-file-status).

To find the offset of a new file, open the decompressed `.bin` in a hex editor and look for the run of `xx xx xx xx LL` entries followed by UTF-16 text, described in [RTZ-format](RTZ-format#text-table). Check by extracting the file, reinjecting it unchanged, and booting the scene.

## Troubleshooting

- `⚠ Fichier manquant sur le disque`: the `.bin` does not exist, run `6_decompress_all_rtz.py` first.
- `⚠ Attention : taille décompressée ≠ header` during decompression: the file is not a regular `.rtz`, check it before patching.
- A scene crashes or loops after reinjection: see its status in [RTZ-file-status](RTZ-file-status); many `fe/tuto_*` files are known to fail.
