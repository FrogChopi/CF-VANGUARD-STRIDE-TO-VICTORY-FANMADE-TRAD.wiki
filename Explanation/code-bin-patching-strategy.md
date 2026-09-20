# `code.bin` patching strategy

Why the `code.bin` strings are patched the way they are. Reference values: [code-bin-layout](code-bin-layout). Commands: [Build-your-first-patched-ROM](Build-your-first-patched-ROM).

## The problem

The strings are read by the program through **pointers**: 4-byte addresses stored in `.rodata` and `.data`. A translation is usually not the same length as the Japanese text. Writing a longer string over the original would overwrite the next one; shrinking or growing the zone would move every following string and require every pointer to be recalculated, and some may not even be found.

Several methods were tried; the one below is the one that worked best.

## The idea: append, then redirect

Instead of editing strings where they are, the translated strings are **added at the end of the file** and the pointers are changed to aim at the new copies. Nothing already in the file moves, so no address that the code relies on changes. `4_inject_from_file.py` does exactly this: it appends `[length][text][separators]` and rewrites each listed pointer.

## Why `.bss` is written into the file

Data added at the end of `code.bin` would land right after `.data` in memory, where the game expects `.bss`. So `.bss` is made a physical part of the file (`2_pad_data.py` inserts zeros after `.data`) and its size is set to 0 in the exheader (`5_patch_exheader.py`). The file's sections now occupy the same addresses in memory as before, and the file can grow at the end freely. The exheader is also updated to the new file size, otherwise the game would not load the appended data.

```text
original :  .text | .rodata | .data |          (.bss added by the system at start)
padded   :  .text | .rodata | .data | .bss(0) | 
patched  :  .text | .rodata | .data | .bss(0) | appended strings…
```

## Finding the strings

The pointer list comes from a decompiler (IDA) that scans for values falling in the UTF-16 zone. The scripts then read the string at each target, up to the next string start.

Some details that come from how the game stores its text:

- **Separators.** Strings end with `00 00` or `FF FF` (sometimes more). They are kept in the CSV and written back so the layout is preserved.
- **Shared tails.** The game sometimes points into the middle of a longer string to reuse its end as a standalone string (for example `…のコストを選んで下さい` also serves as `コストを選んで下さい`). Such a pointer has no separator before its target. `3_extract_from_pointer.py` recovers them as their own rows, so they can be redirected independently.
- **Impostors.** Any 4-byte value that happens to fall inside the zone is exported, whether it is a pointer or not. Injecting a bad "pointer" corrupts unrelated data. Since no static analysis was found to reject them all, the pointer list is cleaned by a boot test: inject everything unchanged, and remove the entries that stop the game from loading ([Find-and-validate-strings-in-code-bin](Find-and-validate-strings-in-code-bin#validate-the-pointers)).
- **Shared pointers.** Two pointers can aim at the same string while only one is used for display; the other may be an internal key.

## Strings that cannot be moved

Some Japanese strings sit **before** the UTF-16 zone and are not referenced by a pointer listed in the export: their address is embedded in the code as an immediate value or in a literal pool. They cannot be redirected, so `4_inject_from_file.py` overwrites them **in place**, over the exact original span. That is why these strings (`furigana_inplace.csv`) have a hard length limit, while the others do not.

## Why the exheader is patched

`code.bin` grows and now contains `.bss`, so three things change in the exheader: the code size, the data size (now `.data + .bss + appended text`, rounded up to a page), and the `.bss` size (0). `5_patch_exheader.py` writes them ([Scripts](Scripts#5_patch_exheaderpy)). The `.data + .bss` values it starts from are hard-coded for Stride to Victory.

## Limits of the method

- The file grows with every translation, and the exheader has to follow (`5_patch_exheader.py`).
- Only the strings reached by a listed pointer, or handled in place, are translated. A string referenced in a way the export did not see stays Japanese.
- The pointer list must be trusted: the method has no defence against a wrong pointer other than the boot test.
