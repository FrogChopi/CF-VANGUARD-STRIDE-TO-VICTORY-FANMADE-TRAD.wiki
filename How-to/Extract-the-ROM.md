# Extract the ROM

Unpack a game image into its `exheader`, `exefs` (with `code.bin`) and `romfs`.

Tools: see [Tools-and-requirements](Tools-and-requirements). Run the commands from your working folder (see [Build-your-first-patched-ROM](Build-your-first-patched-ROM) for the layout).

## From a `.cia`

One command extracts the exheader, exefs and romfs at once, and decompresses the code section:

```powershell
mkdir extract
.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode .\cf_vanguard.cia
```

<details>
<summary>Same thing in several smaller commands</summary>

```powershell
.\ctrtool.exe --contents=extracted .\cf_vanguard.cia
.\ctrtool.exe --romfs=extract/romfs.bin --exefs=extract/exefs.bin extracted.0000.00000000
.\ctrtool.exe --exheader extract/exheader.bin --exefsdir extract/exefs --exefs extract/exefs.bin --decompresscode cf_vanguard.cia
.\ctrtool.exe --exheader extract/exheader.bin --romfsdir extract/romfs --romfs extract/romfs.bin cf_vanguard.cia
```

</details>

## From a decrypted `.3ds`

```powershell
mkdir extract
.\3dstool.exe -x -t cci -f '..\CardFight!! Vanguard G - Stride to Victory!! (Japan).3ds' -0 extract.cxi
.\3dstool.exe -x -t cxi -f extract.cxi --header extract/header.bin --exh extract/exheader.bin --exefs extract/exefs.bin --romfs extract/romfs.bin
.\3dstool.exe -xu -t exefs -f extract/exefs.bin --decompresscode --exefs-dir extract/exefs
.\3dstool.exe -xu -t romfs -f extract/romfs.bin --romfs-dir extract/romfs
```

## Result

- `extract/exefs/` holds the game executable `code.bin` and `banner.bin`
- `extract/romfs/` holds the game assets: `.ctpk` (textures) and `.rtz` (scenes), see [Project-architecture](Project-architecture)
- `extract/exheader.bin` is needed later by `5_patch_exheader.py`

## Before you continue

Copy `extract` to `modified` and only patch the copy. Extraction takes long and a pristine copy saves you from re-running it:

```powershell
Copy-Item -Recurse extract modified
```

## Read the section addresses

`ctrtool` prints the exheader layout. Note the code sections, you need them for [`2_pad_data.py`](Scripts#2_pad_datapy) and [`5_patch_exheader.py`](Scripts#5_patch_exheaderpy). For Stride to Victory:

```text
Name:                   vanguard
Flags:                  01 [compressed]
Remaster version:       0000
Code text address:      0x00100000
Code text size:         0x007D22D4
Code text max pages:    0x000007D3 (0x007D3000)
Code ro address:        0x008D3000
Code ro size:           0x0034BF6C
Code ro max pages:      0x0000034C (0x0034C000)
Code data address:      0x00C1F000
Code data size:         0x001BBF78
Code bss size:          0x001E16FC
```

See [code-bin-layout](code-bin-layout) to convert between these virtual addresses and file offsets.
