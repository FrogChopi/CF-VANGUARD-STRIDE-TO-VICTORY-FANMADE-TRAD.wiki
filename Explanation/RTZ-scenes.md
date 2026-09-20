# How `.rtz` scenes are handled

What an `.rtz` is, why its text can be rewritten, and what is still not understood. Exact layout: [RTZ-format](RTZ-format). Commands: [Extract-and-reinject-rtz-strings](Extract-and-reinject-rtz-strings). Status: [RTZ-file-status](RTZ-file-status).

## What a scene is

An `.rtz` is a small executable used to make one instance of a screen or event: a menu, a dialogue, a tutorial, a fight overlay. It carries its own code, its data, and the text it displays. The files are stored gzip-compressed, so they are decompressed first and recompressed afterwards.

## Why rewriting the text works

The interesting part of a scene is the structured data, and inside it a **text table**: a run of entries, each made of a 4-byte prefix, a 1-byte character count and that many UTF-16 characters, ended by a fixed terminator.

Because every entry states its own length, the table can be rebuilt with strings of any length (up to the 255 characters a one-byte count allows). `8_rtz_batch_inject.py` therefore keeps everything before the table untouched, writes a new table from the CSV, and adds the terminator. Nothing else in the file needs updating, unlike the pointer problem of `code.bin` ([code-bin-patching-strategy](code-bin-patching-strategy)).

The starting point of the table differs for every file, so it is recorded per file in `RTZ.json` and passed to the extraction script.

## What the prefix might be

Each entry is preceded by 4 bytes that the scripts keep unchanged. Their meaning is not known for certain. The working hypothesis is `id id x_pos y_pos`: two identifiers followed by a screen position. It is only a guess, which is why the CSV keeps the bytes and the injection copies them back untouched.

## What is still not understood

- **Rebuilt scenes that fail.** Several tutorial scenes (`fe/tuto_*`) crash, loop, or show visual bugs once translated ([RTZ-file-status](RTZ-file-status)). The cause has not been found yet.
- **Untested files.** Most scenes are `NO_EDITED`: they have been extracted and rebuilt identical, but not translated, so nothing is known about how they react to a translation.
- **`ai/` files.** They contain UTF-8 Japanese before the UTF-16 section, which the scripts do not touch.

The `FULL OK` status is reserved for the scenes whose structure is fully understood.
