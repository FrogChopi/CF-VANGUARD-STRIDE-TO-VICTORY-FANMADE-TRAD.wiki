## INTRO

The `code.bin` is the part of ExeFs was contain the executable code of the game distribued in sections ( with specific permission ) :
```css
.text ( r-x )
.rodata ( r-x )
.data ( rw- )
.bss ( rw- ) 
```

Note : 
- the .bss isn't physically present in the `code.bin`, the section as dynamically allowed after the .data at start of the game ( the size is defined in the [exheader](https://www.3dbrew.org/wiki/NCCH/Extended_Header) )
- the `code.bin` is charged in memory at `0x100000` that cause, if you have a pointer that target `0x949720`, it target the physical adress `0x849720` in the file, in all script you need to indicate the virtual address ( the adress in memory ) 

## HOW TO PATCH IT

Here i've try some method but the better seen to be the following :

### 1 - EXTRACT THE CODE.BIN

See the [ROM_MANAGEMENT SECTION](https://github.com/FrogChopi/CF-VANGUARD-STRIDE-TO-VICTORY-FANMADE-TRAD/wiki/Guides/ROM_MANAGEMENT)
Keep the romfs.bin you need it

### 2 - ANALYZE THE CODE

#### 2.1 - DETECT THE ZONE TO TRAD

Now you need to detect if static strings are present in the code and trad them, actually we have check 2 games ( CF VANGUARD STV / BUDDYFIGHT )
and we have found the same architecture ( here from CF VANGUARD STV ) :

```css
physical_adress => desc
-----------------------
0x0             => .text
0x007D22D4      => padding
0x008D3000      => .rodata
0x00849720      => Start UTF-16 ( zone to trad )
0x00A5046E      => End UTF-16
0x00B1EF6C      => padding
0x00B1F000      => .data
```

How to detect the start of `UTF-16` section ?
FuRyu game seen to have `UTF-16` number at start of the section, try to search individually :
`0000FF11`,`0000FF12`,`0000FF13`,`0000FF14`,`0000FF15`,`0000FF16`,`0000FF17`,`0000FF18`,`0000FF19`

if you find at least 2/3 pattern align, you got it

for the end you can search pattern like :
`5000720069006E0074007D00`, `49006E00540065006C007500670075007D00`, `49006E004800650062007200650077007D00`
or any pattern seen like :
`InCJKCompatibility}`,`InHebrew}`,`InTelugu}`

#### 2.2 - GET THE POINTER LIST

Now we need to get all pointer that target the strings in this zone, to do it's better to use a decompiler like `IDA Pro`
the script we provide work with it, you can also use the [`kynex7510` plugin for IDA](https://github.com/kynex7510/3ds_ida) to auto set you `code.bin` sections from exheader

After IDA analyze the code you can use `scripts/export_from_ida.py` ( replace START/END by vitual address of `UTF-16` section )
The script export all theorical pointer that target between the START and END

### 3 - VALIDATE YOUR DATA
#### 3.1 - EXTRACT YOUR STRINGS

Now you've a pointer list, it's nice !
You can launch the `scripts/extract_from_pointer.py` :
```css
BASE_ADDR         => if your on 3ds don't change it
PATCH_START       => the start of the zone to trad
PATCH_END         => the end of the zone to trad

SEP_BYTES         => the separator between 1 strings

BIN_PATH          => atm use `code.bin`
CSV_INPUT         => your pointers list :)
OUTPUT_CSV        => "extracted_strings.csv"
```
This script export all string in the range based on exported pointers and defined range

Ok see the output file, if you've do well you have something like that :
```csv
pointer_offsets;pointer_value;separators;extract
0x8D3E40;0x00949720;00 00;１
0x8D3E44;0x00949724;00 00;２
0x8D3E48;0x00949728;00 00;３
0x8D3E54;0x0094972C;00 00;６
0x2150B4;0x00949730;00 00 FF FF;<|読|よ|>み<|込|こ|>みに<|失敗|しっぱい|>しました
0xC291A0;0x00949774;00 00 00 00;タイトル<|画面|がめん|>に<|戻|もど|>りますが†よろしいですか？
0xC291A4;0x009497C0;00 00 00 00;<|現在|げんざい|>の<|進行状況|しんこうじょうきょう|>を†セーブしますがよろしいですか？
0xC29190;0x00949824;00 00 00 00;ゲームの<|環境設定|かんきょうせってい|>を<|行|　おこな|>います
0xC29184;0x00949870;00 00;すれちがい<|通信|つうしん|>の<|設定|せってい|>を<|行|おこな|>います
0xC2917C;0x009498C4;00 00 00 00;<|通信|つうしん|>など<|色々|いろいろ|>なファイトを<|行|おこな|>います
0xC29198;0x0094991C;00 00;カードやレシピを<|購入|こうにゅう|>します
0xC29180;0x0094994C;00 00 00 00;<|入手|にゅうしゅ|>したパスワードを<|入力|にゅうりょく|>します
0xC2918C;0x00949998;00 00;ファイトの<|遊|あそ|>び<|方|かた|>を<|確認|かくにん|>します
0xC29188;0x009499E4;00 00 00 00;<|集|あつ|>めたカードを<|確認|かくにん|>します
0xC29178;0x00949A20;00 00 00 00;デッキの<|作成|さくせい|>や<|編集|へんしゅう|>をします
```

#### 3.2 - PREPARE YOUR CODE.BIN

To insert modified string in the game without have to recalculate all pointers, i've used a little trick
I've manually writed the .bss section in the `code.bin` ( and set it at 0 in the exheader ) with this method the file sections stay constant in memory
After, we can just add the modified string at the end of file and just redirect pointers on them

Ok, now we have to fix the .bss in `code.bin`, to do it use `scripts/pad_data.py` :
`python pad_data.py code.bin <.data offset> <.data size> <.bss size> full_padded.bin`

Yeah :) now you have a padded `code.bin`

#### 3.3 - CHECK POINTERS

Now the funiest part ( no )
You need to confirm the extracted pointers
The method to do it is unfortunally really crude :

- 1. You need to insert a certain amount of string at the end of code ( the amount of pointers you want to check from start )
     To do it use the `scripts/inject_from_file.py` ( replace POINTER_CSV by extracted_strings.csv )
- 2. Patch the exheader with `scripts/patch_exheader.py` the command is `python .\patch_exheader.py .\exheader.bin .\full_padded.bin .\full_patched.bin`
- 3. Rebuild the game `.\makerom.exe -f cci -o rebuild_vanguard_stv.3ds -code full_patched.bin -exheader exheader_patched.bin -romfs romfs.bin -rsf modified\cf_vanguard.rsf`

Now launch your game ( i hightly preco to do it with Citra before test on a true console )
Wait the main menu ( the loading as do in 2 time ) if it appear correctly congrat all loaded pointer are correct, now do it while all pointer are not OK
If the game crash / not load at least one of your pointer is incorrect you need to find it decrease the number of loaded pointer to find it and retry
GL & HF

### 4 - PATCH YOUR DATA

Uhuhuh ! Congrat you've do the hard part !
Now feel free to edit strings as you want

To help you i've do little script working with libretranslate api it's `scripts/trad_and_padd.py`
You can launch libretranslate via [docker compose](https://docs.docker.com/compose/) directly install it on your WSL if your on windows ( my opinion )
It's basically working on the same principe to `scripts/inject_from_file.py` it give you a traduced version of extracted_strings.csv
Remplace POINTER_CSV in `scripts/inject_from_file.py` with the traduce version :)

When you've do it your ready to know the fantastic world of `.rtz` files