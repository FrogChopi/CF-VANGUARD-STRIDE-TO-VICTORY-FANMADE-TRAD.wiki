# CTPK format

Reference for `.ctpk` files, the textures of the `romfs` (buttons, titles, phase banners…). Some contain Japanese text and must be redrawn. How to edit them: [Edit-textures-ctpk](Edit-textures-ctpk).

## Container

In the `romfs` a `.ctpk` is stored compressed, exactly like an [`.rtz`](RTZ-format#container):

```text
offset 0  : uint32 LE   size of the decompressed data
offset 4  : gzip stream (compression level 9 when rebuilt)
```

The decompressed data is a standard CTPK texture pack. `ctpk_batch_extract.py` writes it next to the original as `xxx_decompressed.ctpk`; `ctpk_batch_recompress.py` rebuilds `xxx.ctpk` from it ([Scripts](Scripts#ctpk_batch_extractpy)). The `pics/` folder of the repository keeps the image sources as `xxx_decompressed.ctpk.xcf`.

## Textures to translate

Textures identified as containing text, by `romfs` folder. Names are the decompressed files:

```lua
romfs
common
├── card_info
│   ├── clan_decompressed.ctpk
│   ├── fight_sub_icon_decompressed.ctpk
│   └── pack_decompressed.ctpk
├── recipe
│   └── recipe_01_decompressed.ctpk
├── card_icon_decompressed.ctpk
├── common_01_decompressed.ctpk
├── common_02_decompressed.ctpk
├── commu_clan_decompressed.ctpk
├── degree_icon_decompressed.ctpk
├── dif_decompressed.ctpk
├── sub_btn_word_01_decompressed.ctpk
└── yesno_decompressed.ctpk
cutin
└── final_turn_a_decompressed.ctpk
event
└── chr
    ├── 2010_decompressed.ctpk
    └── 2020_decompressed.ctpk
fight
├── btl_start
│   ├── bs_stage_place01_add_decompressed.ctpk
│   ├── bs_stage_place01_decompressed.ctpk
│   ├── bs_stage_place02_add_decompressed.ctpk
│   ├── bs_stage_place02_decompressed.ctpk
│   ├── bs_stage_place03_add_decompressed.ctpk
│   ├── bs_stage_place03_decompressed.ctpk
│   ├── bs_stage_place04_add_decompressed.ctpk
│   ├── bs_stage_place04_decompressed.ctpk
│   ├── bs_stage_place05_add_decompressed.ctpk
│   ├── bs_stage_place05_decompressed.ctpk
│   ├── bs_stage_place06_add_decompressed.ctpk
│   ├── bs_stage_place06_decompressed.ctpk
│   ├── bs_stage_place07_add_decompressed.ctpk
│   ├── bs_stage_place07_decompressed.ctpk
│   ├── bs_stage_place08_add_decompressed.ctpk
│   ├── bs_stage_place08_decompressed.ctpk
│   ├── bs_stage_place09_add_decompressed.ctpk
│   ├── bs_stage_place09_decompressed.ctpk
│   ├── bs_stage_round01_add_decompressed.ctpk
│   ├── bs_stage_round01_decompressed.ctpk
│   ├── bs_stage_round02_add_decompressed.ctpk
│   ├── bs_stage_round02_decompressed.ctpk
│   ├── bs_stage_round03_add_decompressed.ctpk
│   ├── bs_stage_round03_decompressed.ctpk
│   ├── bs_stage_round04_add_decompressed.ctpk
│   ├── bs_stage_round04_decompressed.ctpk
│   ├── bs_stage_round05_add_decompressed.ctpk
│   ├── bs_stage_round05_decompressed.ctpk
│   ├── bs_stage_round06_add_decompressed.ctpk
│   └── bs_stage_round06_decompressed.ctpk
├── eff
│   ├── delete_word_decompressed.ctpk
│   ├── df015_decompressed.ctpk
│   ├── df017a_decompressed.ctpk
│   ├── df018a_decompressed.ctpk
│   ├── df019a_decompressed.ctpk
│   ├── df020_moji_decompressed.ctpk
│   ├── df115_decompressed.ctpk
│   ├── df201_decompressed.ctpk
│   ├── df203_decompressed.ctpk
│   ├── df204_decompressed.ctpk
│   ├── pf003_decompressed.ctpk
│   └── world_word_decompressed.ctpk
├── phase
│   ├── phase_text001_decompressed.ctpk
│   ├── phase_text002_decompressed.ctpk
│   ├── phase_text003_decompressed.ctpk
│   ├── phase_text004_decompressed.ctpk
│   ├── phase_text005_decompressed.ctpk
│   ├── phase_text006_decompressed.ctpk
│   ├── phase_text101_decompressed.ctpk
│   ├── phase_text102_decompressed.ctpk
│   ├── phase_text103_decompressed.ctpk
│   ├── phase_text104_decompressed.ctpk
│   ├── phase_text105_decompressed.ctpk
│   ├── phase_text106_decompressed.ctpk
│   ├── standup_decompressed.ctpk
│   ├── win_01_decompressed.ctpk
│   └── win_02_decompressed.ctpk
├── result
│   ├── result_rank2_decompressed.ctpk
│   └── result_tex_decompressed.ctpk
├── system
│   ├── fight_sys_01_decompressed.ctpk
│   ├── fight_sys_02_decompressed.ctpk
│   ├── initiative_01_decompressed.ctpk
│   ├── phase_tree_decompressed.ctpk
│   ├── sentinel_decompressed.ctpk
│   ├── subject01_decompressed.ctpk
│   └── subject02_decompressed.ctpk
└── staff
    └── tex01_decompressed.ctpk
system
├── wmap
│   ├── sys_g
│   │   └── wmap_g01_decompressed.ctpk
│   ├── sys_v
│   │   └── wmap_v01_decompressed.ctpk
│   ├── wmap_ch01_decompressed.ctpk
│   ├── wmap_ch02_decompressed.ctpk
│   └── wmap_sys00_decompressed.ctpk
├── collect01_decompressed.ctpk
├── custom_icon0_decompressed.ctpk
├── custom_icon1_decompressed.ctpk
├── custom_icon2_decompressed.ctpk
├── custom00_decompressed.ctpk
├── deck_01_decompressed.ctpk
├── fc01_decompressed.ctpk
├── fiva_gradeup_decompressed.ctpk
├── fiva_name00_decompressed.ctpk
├── fiva_name01_decompressed.ctpk
├── fiva_name02_decompressed.ctpk
├── fiva_name03_decompressed.ctpk
├── fiva_name04_decompressed.ctpk
├── fiva_name05_decompressed.ctpk
├── fiva_name06_decompressed.ctpk
├── fiva_name07_decompressed.ctpk
├── fiva_name08_decompressed.ctpk
├── fiva_name09_decompressed.ctpk
├── fiva_name10_decompressed.ctpk
├── fiva_name11_decompressed.ctpk
├── fiva_name12_decompressed.ctpk
├── fiva_name13_decompressed.ctpk
├── fiva_name14_decompressed.ctpk
├── fiva_name15_decompressed.ctpk
├── fiva_name16_decompressed.ctpk
├── fiva_name17_decompressed.ctpk
├── fiva_sys01_decompressed.ctpk
├── fspace01_decompressed.ctpk
├── option_01_decompressed.ctpk
├── quest_start01_decompressed.ctpk
├── regu01_decompressed.ctpk
├── regu02_decompressed.ctpk
├── regu03_decompressed.ctpk
├── regu04_decompressed.ctpk
├── regu05_decompressed.ctpk
├── regu06_decompressed.ctpk
├── regu07_decompressed.ctpk
├── shop00_decompressed.ctpk
├── stpasscfg00_decompressed.ctpk
├── tournament01_decompressed.ctpk
├── tuto01_decompressed.ctpk
├── tuto02_decompressed.ctpk
├── tuto03_decompressed.ctpk
├── tuto04_decompressed.ctpk
├── tuto05_decompressed.ctpk
├── tuto06_decompressed.ctpk
└── tuto07_decompressed.ctpk
title
└── ci00_decompressed.ctpk
```
