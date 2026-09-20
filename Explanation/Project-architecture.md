# Project architecture

Why the project is organised the way it is, and how the pieces fit together. For the steps see [Build-your-first-patched-ROM](Build-your-first-patched-ROM); for the exact behaviour of each script see [Scripts](Scripts).

## The game as a set of files

The game is distributed as a `.cia` and is made of two parts:

- **ExeFs** holds `code.bin`, the executable code. It also contains static strings (menu texts, help texts, card names…) that are part of the program itself.
- **RomFs** holds the assets:
  - `.ctpk` files are textures. Any text drawn inside an image can only be translated by redrawing the image.
  - `.rtz` files are scenes: small compiled programs that hold dialogue, menus and their text.

Text therefore lives in three places, each with its own technique:

| Where | Nature | How it is translated |
|---|---|---|
| `code.bin` | UTF-16 strings referenced by pointers | extract with the pointer list, write back and repoint ([code-bin-patching-strategy](code-bin-patching-strategy)) |
| `.rtz` | UTF-16 text table inside each scene | extract and rebuild the text table ([RTZ-scenes](RTZ-scenes)) |
| `.ctpk` | pixels | redraw the images ([Edit-textures-ctpk](Edit-textures-ctpk)) |

## The pipeline

```text
                ┌────────── code.bin ──────────┐
 .cia ─ extract ┤ pad → extract → translate →  ├─ makerom ─→ .3ds
                │ inject → patch exheader      │
                ├────────── .rtz ──────────────┤
                │ decompress → extract →       │
                │ translate → inject → compress│
                ├────────── .ctpk ─────────────┤
                │ decompress → edit → compress │
                └────→ romfs rebuilt (3dstool) ┘
```

Three tracks that only meet at the end. That is why a change on one of them only needs that track and the final assembly to be redone ([Rebuild-the-ROM](Rebuild-the-ROM)).

## Why scripts and CSV files

The translation work is done on CSV files: one row per string, one text column to translate. The scripts do the binary work, so translators never touch the binaries, and the CSV files can be diffed and reviewed like any other text. The scripts and the walkthrough they implement are the reference of the pipeline; the wiki describes them.

Constants (addresses, file names) are written at the top of the scripts instead of being command-line options. This keeps each command short for the one game the project targets, at the price of editing the scripts for another game ([Adapt-the-scripts-to-another-game](Adapt-the-scripts-to-another-game)).

## One engine, several games

The tooling is meant to be reused for the other FuRyu 3DS titles that share this engine: Ride to Victory, Lock on Victory, and the two Future Card Buddyfight games. `code.bin` has the same architecture in Stride to Victory and Buddyfight (both were checked), so the same search patterns and scripts apply.

## Where the hard parts are

- Pointers exported from IDA include impostors; only a boot test tells them apart ([Find-and-validate-strings-in-code-bin](Find-and-validate-strings-in-code-bin#validate-the-pointers)).
- `.rtz` scenes are partly understood: some translated scenes crash the game ([RTZ-file-status](RTZ-file-status)).
- Text must fit: fixed-size strings, 255 characters per `.rtz` string, and lines that fit the screen ([Translation-conventions](Translation-conventions#length)).
