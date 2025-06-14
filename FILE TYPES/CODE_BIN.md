# CODE.BIN

## INTRO

`code.bin` contain the core code of the game

The principal problem here is the size indicate in the header is wrong :
```css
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
Code data max pages:    0x000001BC (0x001BC000)
Code bss size:          0x001E16FC
Code stack size:        0x00010000
```

`0x007D22D4 + 0x0034BF6C + 0x001BBF78 + 0x001E16FC = 0xEBB8B4 => 15448244 octets` but the size extracted of `code.bin` is 13479936 octets
Actually the trad is ok but, that was better if we can edit the segments sizes

## TOOLS
- `kynex7510` [plugin for IDA](https://github.com/kynex7510/3ds_ida)
- `IDA_export_pointers.py` => export pointer with value in the data range
- `IDA_export_section_sizes.py` => export sections sizes
- `code_bin_trad_no_extend.py` traduce `code.bin` into `code_patched.bin`


## ABOUT THE STRUCTURE

Global structure

```css
000000 => UTF-8
849720 => Start UTF-16
849730 => Debut de la zone a traduire ( text )
A5046E => Fin de la zone a traduire
A51D70 => End UTF-16
CD2324 => UTF-8
CDB073 => End File
```

Zone to traduce

```css
0x 849720
<error_message>
0x84AF30
<menu/info_message>
0x84CAD0
<card_names>
0x84D6F0
<effect_text>
0x85BA10
<flavor_text + artist + booster>
    @42 => booster
    @43 => second artist
    @44 => colorist
    @40 => flavor text
    @41 => artist
    - after artist if \x0000 separator that a card name list while no @
0x93A6A0 => 寿
<text about characters ?>
0x943EE0
<dialogues> and other strings
0x953C40
<card_data>
0xA5046
```