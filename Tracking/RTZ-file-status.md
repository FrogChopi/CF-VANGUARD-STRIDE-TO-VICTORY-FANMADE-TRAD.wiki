# RTZ file status

Per-file translation status of the `.rtz` scenes listed in [`files/RTZ.json`](https://github.com/FrogChopi/CF-VANGUARD-STRIDE-TO-VICTORY-FANMADE-TRAD/blob/main/files/RTZ.json), the same file that drives `scripts/7_rtz_batch_extract.py` (see [Scripts](Scripts)). This page is generated from it; if they disagree, the JSON wins.

`RTZ.json` only lists the files that were analysed (420 entries), so a `.rtz` of the `romfs` that does not appear here has not been looked at yet.

For the global picture see [Tracking](Tracking). For the file format see [RTZ-format](RTZ-format).

## Legend

| Status | Meaning |
|---|---|
| `NO_EDITED` | text table found and extracted; the file is identical to the original (nothing translated yet) |
| `OK` | translated and tested in game, works |
| `NOT_SURE` | translated or extracted, but no way found yet to check that it works |
| `ERROR : …` | modified but the game misbehaves; the description gives the symptom |
| `FULL OK` | translated, works, and the structure is fully understood (strings of a different length are safe) |
| `not set` | text table offset known, but no status recorded in `RTZ.json` |
| `NO_CARACTER` | no text table found: no offset and no status in `RTZ.json` |

The offset is where the text table starts in the **decompressed** `.bin`; it is the value given to `7_rtz_batch_extract.py`.

## Summary

| Folder | Files | With offset | Statuses |
|---|---|---|---|
| [`ai/`](#ai) | 102 | 102 | NO_EDITED: 102 |
| [`common/`](#common) | 4 | 4 | NO_EDITED: 4 |
| [`cutin/`](#cutin) | 1 | 1 | NO_EDITED: 1 |
| [`event/`](#event) | 1 | 1 | NO_EDITED: 1 |
| [`fe/`](#fe) | 20 | 20 | NOT_SURE: 1, OK: 5, ERROR : crash + loop: 4, ERROR : crash: 5, ERROR : infinite loading: 1, ERROR : visual bug + crash + loop: 2, ERROR : crash + loop ( tuto 18 ): 1, ERROR : crash ( tuto 19 ): 1 |
| [`fight/`](#fight) | 7 | 7 | NOT_SURE: 7 |
| [`script/`](#script) | 217 | 217 | NO_EDITED: 217 |
| [`staff/`](#staff) | 1 | 0 | NO_CARACTER: 1 |
| [`system/`](#system) | 65 | 12 | NO_CARACTER: 53, not set: 12 |
| [`title/`](#title) | 2 | 0 | NO_CARACTER: 2 |

## ai

> These files have UTF-8 Japanese text before the UTF-16 section.

| File | Offset | Status |
|---|---|---|
| `000.rtz` | `0x151B6` | NO_EDITED |
| `001.rtz` | `0xE6B8` | NO_EDITED |
| `002.rtz` | `0xE7C6` | NO_EDITED |
| `003.rtz` | `0xE7A2` | NO_EDITED |
| `004.rtz` | `0xE65A` | NO_EDITED |
| `005.rtz` | `0xE54D` | NO_EDITED |
| `006.rtz` | `0xE549` | NO_EDITED |
| `007.rtz` | `0xE64B` | NO_EDITED |
| `008.rtz` | `0xE534` | NO_EDITED |
| `009.rtz` | `0xE530` | NO_EDITED |
| `010.rtz` | `0xE7BE` | NO_EDITED |
| `011.rtz` | `0xE532` | NO_EDITED |
| `012.rtz` | `0xE538` | NO_EDITED |
| `013.rtz` | `0xE61A` | NO_EDITED |
| `014.rtz` | `0xE6D1` | NO_EDITED |
| `015.rtz` | `0xE530` | NO_EDITED |
| `016.rtz` | `0xE534` | NO_EDITED |
| `017.rtz` | `0xE532` | NO_EDITED |
| `018.rtz` | `0xE532` | NO_EDITED |
| `019.rtz` | `0xE662` | NO_EDITED |
| `020.rtz` | `0xE703` | NO_EDITED |
| `021.rtz` | `0xE861` | NO_EDITED |
| `022.rtz` | `0xE664` | NO_EDITED |
| `023.rtz` | `0xE564` | NO_EDITED |
| `024.rtz` | `0xE6BE` | NO_EDITED |
| `025.rtz` | `0xE567` | NO_EDITED |
| `026.rtz` | `0x151D1` | NO_EDITED |
| `027.rtz` | `0xE811` | NO_EDITED |
| `028.rtz` | `0xE5B7` | NO_EDITED |
| `029.rtz` | `0xE517` | NO_EDITED |
| `030.rtz` | `0xE562` | NO_EDITED |
| `031.rtz` | `0xE806` | NO_EDITED |
| `032.rtz` | `0x151D1` | NO_EDITED |
| `033.rtz` | `0xE569` | NO_EDITED |
| `034.rtz` | `0xE635` | NO_EDITED |
| `035.rtz` | `0xE60F` | NO_EDITED |
| `036.rtz` | `0xE598` | NO_EDITED |
| `037.rtz` | `0xE564` | NO_EDITED |
| `038.rtz` | `0xE566` | NO_EDITED |
| `039.rtz` | `0xE6D1` | NO_EDITED |
| `040.rtz` | `0xE78C` | NO_EDITED |
| `041.rtz` | `0xF7D0` | NO_EDITED |
| `042.rtz` | `0x107D7` | NO_EDITED |
| `043.rtz` | `0x10763` | NO_EDITED |
| `044.rtz` | `0x117BA` | NO_EDITED |
| `045.rtz` | `0x100D1` | NO_EDITED |
| `046.rtz` | `0x11553` | NO_EDITED |
| `047.rtz` | `0xF68F` | NO_EDITED |
| `048.rtz` | `0xEF30` | NO_EDITED |
| `049.rtz` | `0x10334` | NO_EDITED |
| `050.rtz` | `0x1034F` | NO_EDITED |
| `051.rtz` | `0xF1D2` | NO_EDITED |
| `052.rtz` | `0xF090` | NO_EDITED |
| `053.rtz` | `0xF0DB` | NO_EDITED |
| `054.rtz` | `0x10C91` | NO_EDITED |
| `055.rtz` | `0x113CD` | NO_EDITED |
| `056.rtz` | `0x1012E` | NO_EDITED |
| `057.rtz` | `0xF293` | NO_EDITED |
| `058.rtz` | `0xFD2D` | NO_EDITED |
| `059.rtz` | `0xF679` | NO_EDITED |
| `060.rtz` | `0xFA70` | NO_EDITED |
| `061.rtz` | `0xFBB3` | NO_EDITED |
| `062.rtz` | `0xEF90` | NO_EDITED |
| `063.rtz` | `0x103A0` | NO_EDITED |
| `064.rtz` | `0xF84B` | NO_EDITED |
| `065.rtz` | `0x10C36` | NO_EDITED |
| `066.rtz` | `0x10E35` | NO_EDITED |
| `067.rtz` | `0xFF9C` | NO_EDITED |
| `068.rtz` | `0x10E64` | NO_EDITED |
| `069.rtz` | `0x11A67` | NO_EDITED |
| `070.rtz` | `0x10FCD` | NO_EDITED |
| `071.rtz` | `0x1050C` | NO_EDITED |
| `072.rtz` | `0x1039C` | NO_EDITED |
| `073.rtz` | `0xF435` | NO_EDITED |
| `074.rtz` | `0x107CE` | NO_EDITED |
| `075.rtz` | `0xFC74` | NO_EDITED |
| `076.rtz` | `0x10DE5` | NO_EDITED |
| `077.rtz` | `0x102DF` | NO_EDITED |
| `078.rtz` | `0x108AE` | NO_EDITED |
| `079.rtz` | `0x10638` | NO_EDITED |
| `080.rtz` | `0x10D0C` | NO_EDITED |
| `081.rtz` | `0xFB7A` | NO_EDITED |
| `082.rtz` | `0x1009B` | NO_EDITED |
| `083.rtz` | `0xF3B1` | NO_EDITED |
| `084.rtz` | `0xFF65` | NO_EDITED |
| `085.rtz` | `0x113C1` | NO_EDITED |
| `086.rtz` | `0x10882` | NO_EDITED |
| `087.rtz` | `0x100AC` | NO_EDITED |
| `088.rtz` | `0x10F09` | NO_EDITED |
| `089.rtz` | `0xF8D4` | NO_EDITED |
| `090.rtz` | `0x102BD` | NO_EDITED |
| `091.rtz` | `0xF84B` | NO_EDITED |
| `092.rtz` | `0x11821` | NO_EDITED |
| `093.rtz` | `0x108E7` | NO_EDITED |
| `094.rtz` | `0x1030C` | NO_EDITED |
| `095.rtz` | `0x10C57` | NO_EDITED |
| `096.rtz` | `0xFD1B` | NO_EDITED |
| `097.rtz` | `0x103A3` | NO_EDITED |
| `098.rtz` | `0x106D4` | NO_EDITED |
| `099.rtz` | `0xE662` | NO_EDITED |
| `100.rtz` | `0xF339` | NO_EDITED |
| `101.rtz` | `0x10959` | NO_EDITED |

## common

| File | Offset | Status |
|---|---|---|
| `choice.rtz` | `0x0BC6` | NO_EDITED |
| `line_mess.rtz` | `0x60D0` | NO_EDITED |
| `skip_yn.rtz` | `0x0827` | NO_EDITED |
| `yesno.rtz` | `0x9DA4` | NO_EDITED |

## cutin

| File | Offset | Status |
|---|---|---|
| `cutin.rtz` | `0x4F0C` | NO_EDITED |

## event

| File | Offset | Status |
|---|---|---|
| `evview.rtz` | `0x4D89` | NO_EDITED |

## fe

| File | Offset | Status |
|---|---|---|
| `fe0001.rtz` | `0x17A5` | NOT_SURE |
| `tuto_001.rtz` | `0x1C1F` | OK |
| `tuto_002.rtz` | `0x1AAF` | OK |
| `tuto_003.rtz` | `0x1907` | OK |
| `tuto_004.rtz` | `0x1772` | ERROR : crash + loop |
| `tuto_005.rtz` | `0x1924` | ERROR : crash |
| `tuto_006.rtz` | `0x1E20` | ERROR : infinite loading |
| `tuto_007.rtz` | `0x27DA` | ERROR : crash |
| `tuto_008.rtz` | `0x22F2` | ERROR : crash |
| `tuto_009.rtz` | `0x19DE` | OK |
| `tuto_010.rtz` | `0x1CE5` | ERROR : crash |
| `tuto_011.rtz` | `0x22D7` | OK |
| `tuto_012.rtz` | `0x209A` | ERROR : crash + loop |
| `tuto_013.rtz` | `0x2346` | ERROR : visual bug + crash + loop |
| `tuto_014.rtz` | `0x1B69` | ERROR : crash + loop |
| `tuto_015.rtz` | `0x1CC5` | ERROR : crash + loop |
| `tuto_016.rtz` | `0x2701` | ERROR : crash |
| `tuto_017.rtz` | `0x1958` | ERROR : visual bug + crash + loop |
| `tuto_019.rtz` | `0x1BFE` | ERROR : crash + loop ( tuto 18 ) |
| `tuto_020.rtz` | `0x1FFA` | ERROR : crash ( tuto 19 ) |

## fight

| File | Offset | Status |
|---|---|---|
| `_fight_yesno.rtz` | `0x0AFA` | NOT_SURE |
| `btn_help.rtz` | `0x0ECA` | NOT_SURE |
| `fight_result.rtz` | `0x9789` | NOT_SURE |
| `fight_signup.rtz` | `0x8690` | NOT_SURE |
| `fighter_info.rtz` | `0x191E` | NOT_SURE |
| `help_window.rtz` | `0x0932` | NOT_SURE |
| `sys_menu.rtz` | `0x0FEB` | NOT_SURE |

## script

| File | Offset | Status |
|---|---|---|
| `EV_CR_01.rtz` | `0x58A1` | NO_EDITED |
| `EV_CR_02.rtz` | `0x58AA` | NO_EDITED |
| `EV_CR_03.rtz` | `0x5ACC` | NO_EDITED |
| `EV_CR_04.rtz` | `0x2E8F` | NO_EDITED |
| `EV_CR_05.rtz` | `0x5AAC` | NO_EDITED |
| `EV_CR_06.rtz` | `0x5AAC` | NO_EDITED |
| `EV_CR_07.rtz` | `0x5AAC` | NO_EDITED |
| `EV_CR_08.rtz` | `0x5AAC` | NO_EDITED |
| `EV_CR_09.rtz` | `0x5ABC` | NO_EDITED |
| `EV_G_01.rtz` | `0x59A3` | NO_EDITED |
| `EV_G_02.rtz` | `0x508A` | NO_EDITED |
| `EV_G_03.rtz` | `0x5A05` | NO_EDITED |
| `EV_G_03_04.rtz` | `0x4E1E` | NO_EDITED |
| `EV_G_04.rtz` | `0x543F` | NO_EDITED |
| `EV_G_05.rtz` | `0x5778` | NO_EDITED |
| `EV_G_06.rtz` | `0x565A` | NO_EDITED |
| `EV_G_07.rtz` | `0x4F95` | NO_EDITED |
| `EV_G_08.rtz` | `0x5B26` | NO_EDITED |
| `EV_G_09.rtz` | `0x561A` | NO_EDITED |
| `EV_G_10.rtz` | `0x67E4` | NO_EDITED |
| `EV_G_11.rtz` | `0x5D87` | NO_EDITED |
| `EV_G_12.rtz` | `0x5B2F` | NO_EDITED |
| `EV_G_13.rtz` | `0x5780` | NO_EDITED |
| `EV_G_14.rtz` | `0x54FB` | NO_EDITED |
| `EV_G_15.rtz` | `0x5B75` | NO_EDITED |
| `EV_G_16.rtz` | `0x55EF` | NO_EDITED |
| `EV_G_17.rtz` | `0x5AAF` | NO_EDITED |
| `EV_G_18.rtz` | `0x6092` | NO_EDITED |
| `EV_G_19.rtz` | `0x5C41` | NO_EDITED |
| `EV_G_19_01.rtz` | `0x5463` | NO_EDITED |
| `EV_G_20.rtz` | `0x6147` | NO_EDITED |
| `EV_G_21.rtz` | `0x5D16` | NO_EDITED |
| `EV_G_22.rtz` | `0x5E5F` | NO_EDITED |
| `EV_G_23.rtz` | `0x5395` | NO_EDITED |
| `EV_G_24.rtz` | `0x55B3` | NO_EDITED |
| `EV_G_25.rtz` | `0x6688` | NO_EDITED |
| `EV_G_25_B.rtz` | `0x5867` | NO_EDITED |
| `EV_G_26.rtz` | `0x56C2` | NO_EDITED |
| `EV_G_27.rtz` | `0x5E0D` | NO_EDITED |
| `EV_G_28_A.rtz` | `0x608C` | NO_EDITED |
| `EV_G_29_A.rtz` | `0x6231` | NO_EDITED |
| `EV_G_30_A_END.rtz` | `0x4955` | NO_EDITED |
| `EV_G_31_B.rtz` | `0x5547` | NO_EDITED |
| `EV_G_32_B_NEND.rtz` | `0x5BF8` | NO_EDITED |
| `EV_G_33_B.rtz` | `0x65DE` | NO_EDITED |
| `EV_G_34_B_GEND.rtz` | `0x56DA` | NO_EDITED |
| `EV_G_35_B.rtz` | `0x560F` | NO_EDITED |
| `EV_G_35_B_01.rtz` | `0x6003` | NO_EDITED |
| `EV_G_35_B_02.rtz` | `0x5CE8` | NO_EDITED |
| `EV_G_35_B_03.rtz` | `0x63E0` | NO_EDITED |
| `EV_G_35_B_04.rtz` | `0x53BD` | NO_EDITED |
| `EV_G_36_B_TEND.rtz` | `0x5C03` | NO_EDITED |
| `EV_SH_01.rtz` | `0x4E26` | NO_EDITED |
| `EV_SH_02.rtz` | `0x5275` | NO_EDITED |
| `EV_SH_03.rtz` | `0x5C36` | NO_EDITED |
| `EV_SH_04.rtz` | `0x48C8` | NO_EDITED |
| `EV_V_01.rtz` | `0x4FEF` | NO_EDITED |
| `EV_V_AS_01.rtz` | `0x5CF1` | NO_EDITED |
| `EV_V_AS_02.rtz` | `0x58E4` | NO_EDITED |
| `EV_V_AS_03.rtz` | `0x557D` | NO_EDITED |
| `EV_V_AS_04.rtz` | `0x5722` | NO_EDITED |
| `EV_V_AS_05.rtz` | `0x5660` | NO_EDITED |
| `EV_V_AS_06.rtz` | `0x56CA` | NO_EDITED |
| `EV_V_AS_07.rtz` | `0x5D8D` | NO_EDITED |
| `EV_V_AS_C_01.rtz` | `0x64A9` | NO_EDITED |
| `EV_V_GO_01.rtz` | `0x5818` | NO_EDITED |
| `EV_V_GO_02.rtz` | `0x62DB` | NO_EDITED |
| `EV_V_GO_03.rtz` | `0x569A` | NO_EDITED |
| `EV_V_GO_04.rtz` | `0x5A8F` | NO_EDITED |
| `EV_V_GO_05.rtz` | `0x6648` | NO_EDITED |
| `EV_V_KK_01.rtz` | `0x62C7` | NO_EDITED |
| `EV_V_KK_02.rtz` | `0x59E2` | NO_EDITED |
| `EV_V_KK_03.rtz` | `0x5D05` | NO_EDITED |
| `EV_V_KK_04.rtz` | `0x5ABF` | NO_EDITED |
| `EV_V_KK_05.rtz` | `0x6E38` | NO_EDITED |
| `EV_V_KM_01.rtz` | `0x63AE` | NO_EDITED |
| `EV_V_KM_02.rtz` | `0x56C0` | NO_EDITED |
| `EV_V_KM_03.rtz` | `0x5562` | NO_EDITED |
| `EV_V_KM_04.rtz` | `0x61F9` | NO_EDITED |
| `EV_V_KM_05.rtz` | `0x61EB` | NO_EDITED |
| `EV_V_LS_01.rtz` | `0x5731` | NO_EDITED |
| `EV_V_LS_02.rtz` | `0x58FA` | NO_EDITED |
| `EV_V_LS_03.rtz` | `0x55A3` | NO_EDITED |
| `EV_V_LS_04.rtz` | `0x5BBC` | NO_EDITED |
| `EV_V_LS_05.rtz` | `0x61C9` | NO_EDITED |
| `EV_V_MT_01.rtz` | `0x5E4E` | NO_EDITED |
| `EV_V_MT_02.rtz` | `0x5E74` | NO_EDITED |
| `EV_V_MT_03.rtz` | `0x6575` | NO_EDITED |
| `EV_V_MT_04.rtz` | `0x5FF2` | NO_EDITED |
| `EV_V_MT_05.rtz` | `0x6081` | NO_EDITED |
| `EV_V_NI_01.rtz` | `0x5B42` | NO_EDITED |
| `EV_V_NI_02.rtz` | `0x5B48` | NO_EDITED |
| `EV_V_NI_03.rtz` | `0x5922` | NO_EDITED |
| `EV_V_NI_04.rtz` | `0x5CF7` | NO_EDITED |
| `EV_V_NI_05.rtz` | `0x73FF` | NO_EDITED |
| `EV_V_RS_01.rtz` | `0x5DCB` | NO_EDITED |
| `EV_V_RS_02.rtz` | `0x568B` | NO_EDITED |
| `EV_V_RS_03.rtz` | `0x5800` | NO_EDITED |
| `EV_V_RS_04.rtz` | `0x5E4B` | NO_EDITED |
| `EV_V_RS_05.rtz` | `0x5B60` | NO_EDITED |
| `EV_V_RS_06.rtz` | `0x5C72` | NO_EDITED |
| `EV_V_RS_07.rtz` | `0x649D` | NO_EDITED |
| `EV_V_TK_01.rtz` | `0x5CB7` | NO_EDITED |
| `EV_V_TK_02.rtz` | `0x570F` | NO_EDITED |
| `EV_V_TK_03.rtz` | `0x5544` | NO_EDITED |
| `EV_V_TK_04.rtz` | `0x5698` | NO_EDITED |
| `EV_V_TK_05.rtz` | `0x57E2` | NO_EDITED |
| `EV_V_TK_06.rtz` | `0x579D` | NO_EDITED |
| `EV_V_TK_07.rtz` | `0x61A4` | NO_EDITED |
| `EV_V_TM_01.rtz` | `0x5FC6` | NO_EDITED |
| `EV_V_TM_02.rtz` | `0x5806` | NO_EDITED |
| `EV_V_TM_03.rtz` | `0x5831` | NO_EDITED |
| `EV_V_TM_04.rtz` | `0x5F4C` | NO_EDITED |
| `EV_V_TM_05.rtz` | `0x5FF1` | NO_EDITED |
| `FEV_BS_G_01.rtz` | `0x5D5E` | NO_EDITED |
| `FEV_BS_G_02.rtz` | `0x5D5E` | NO_EDITED |
| `FEV_BS_G_03.rtz` | `0x5D5E` | NO_EDITED |
| `FEV_BS_G_04.rtz` | `0x5D5E` | NO_EDITED |
| `FEV_BS_G_05.rtz` | `0x5D4C` | NO_EDITED |
| `FEV_BS_G_06.rtz` | `0x5D5E` | NO_EDITED |
| `FEV_BS_G_07.rtz` | `0x5D5E` | NO_EDITED |
| `FEV_BS_G_08.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_09.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_10.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_11.rtz` | `0x5D85` | NO_EDITED |
| `FEV_BS_G_12.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_13.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_14.rtz` | `0x5D89` | NO_EDITED |
| `FEV_BS_G_15.rtz` | `0x5D36` | NO_EDITED |
| `FEV_BS_G_16.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_17.rtz` | `0x5D64` | NO_EDITED |
| `FEV_BS_G_18.rtz` | `0x5D6A` | NO_EDITED |
| `FEV_BS_G_19.rtz` | `0x5D8F` | NO_EDITED |
| `FEV_BS_G_20.rtz` | `0x5D6A` | NO_EDITED |
| `FEV_BS_G_21.rtz` | `0x5D8F` | NO_EDITED |
| `FEV_BS_G_22.rtz` | `0x5D58` | NO_EDITED |
| `FEV_BS_G_23.rtz` | `0x5D45` | NO_EDITED |
| `FEV_BS_G_24.rtz` | `0x5D65` | NO_EDITED |
| `FEV_BS_G_25.rtz` | `0x5D63` | NO_EDITED |
| `FEV_BS_G_26.rtz` | `0x5DAF` | NO_EDITED |
| `FEV_BS_G_27.rtz` | `0x5DF8` | NO_EDITED |
| `FEV_BS_G_28.rtz` | `0x5F7E` | NO_EDITED |
| `FEV_G_C_01.rtz` | `0x5F26` | NO_EDITED |
| `FEV_G_C_02.rtz` | `0x62D4` | NO_EDITED |
| `FEV_G_C_03.rtz` | `0x5F64` | NO_EDITED |
| `FEV_G_C_04.rtz` | `0x5FE7` | NO_EDITED |
| `FEV_G_C_05.rtz` | `0x6138` | NO_EDITED |
| `FEV_G_C_06.rtz` | `0x5A76` | NO_EDITED |
| `FEV_G_C_07.rtz` | `0x51B6` | NO_EDITED |
| `FEV_G_C_08.rtz` | `0x5E14` | NO_EDITED |
| `FEV_G_C_09.rtz` | `0x5B1E` | NO_EDITED |
| `FEV_G_C_10.rtz` | `0x57EE` | NO_EDITED |
| `FEV_G_GUP_01.rtz` | `0x5D8F` | NO_EDITED |
| `FEV_G_H_01.rtz` | `0x638B` | NO_EDITED |
| `FEV_G_H_02.rtz` | `0x63F7` | NO_EDITED |
| `FEV_G_H_03.rtz` | `0x5676` | NO_EDITED |
| `FEV_G_H_04.rtz` | `0x550A` | NO_EDITED |
| `FEV_G_N_01.rtz` | `0x54F2` | NO_EDITED |
| `FEV_G_N_02.rtz` | `0x5186` | NO_EDITED |
| `FEV_G_N_03.rtz` | `0x51B6` | NO_EDITED |
| `FEV_G_N_04.rtz` | `0x5DE3` | NO_EDITED |
| `FEV_G_N_05.rtz` | `0x6223` | NO_EDITED |
| `FEV_G_N_06.rtz` | `0x6ADA` | NO_EDITED |
| `FEV_G_N_07.rtz` | `0x5ABD` | NO_EDITED |
| `FEV_G_N_08.rtz` | `0x57E0` | NO_EDITED |
| `FEV_G_N_09.rtz` | `0x5CEC` | NO_EDITED |
| `FEV_G_N_10.rtz` | `0x6472` | NO_EDITED |
| `FEV_G_N_11.rtz` | `0x5BEE` | NO_EDITED |
| `FEV_G_N_12.rtz` | `0x5372` | NO_EDITED |
| `FEV_G_N_13.rtz` | `0x62FE` | NO_EDITED |
| `FEV_G_N_14.rtz` | `0x58F1` | NO_EDITED |
| `FEV_G_N_15.rtz` | `0x624E` | NO_EDITED |
| `FEV_G_N_16.rtz` | `0x5B4E` | NO_EDITED |
| `FEV_G_N_17.rtz` | `0x5BBE` | NO_EDITED |
| `FEV_G_N_18.rtz` | `0x6013` | NO_EDITED |
| `FEV_G_N_19.rtz` | `0x523D` | NO_EDITED |
| `FEV_G_N_20.rtz` | `0x5CA5` | NO_EDITED |
| `FEV_G_S_01.rtz` | `0x6AD3` | NO_EDITED |
| `FEV_G_S_02.rtz` | `0x6238` | NO_EDITED |
| `FEV_G_S_03.rtz` | `0x5905` | NO_EDITED |
| `FEV_G_S_04.rtz` | `0x5CCA` | NO_EDITED |
| `FEV_G_S_05.rtz` | `0x62CD` | NO_EDITED |
| `FEV_V_AS_C_01.rtz` | `0x648C` | NO_EDITED |
| `FEV_V_AS_C_02.rtz` | `0x6270` | NO_EDITED |
| `FEV_V_AS_N_01.rtz` | `0x6D0E` | NO_EDITED |
| `FEV_V_KK_C_01.rtz` | `0x50DD` | NO_EDITED |
| `FEV_V_KK_C_02.rtz` | `0x5A09` | NO_EDITED |
| `FEV_V_LS_C_01.rtz` | `0x5E1D` | NO_EDITED |
| `FEV_V_LS_C_02.rtz` | `0x5A30` | NO_EDITED |
| `FEV_V_MT_C_01.rtz` | `0x65CD` | NO_EDITED |
| `FEV_V_MT_S_01.rtz` | `0x55FF` | NO_EDITED |
| `FEV_V_NI_C_01.rtz` | `0x6664` | NO_EDITED |
| `FEV_V_NI_C_02.rtz` | `0x5DC6` | NO_EDITED |
| `FEV_V_RS_N_01.rtz` | `0x5A0D` | NO_EDITED |
| `FEV_V_TK_N_01.rtz` | `0x526D` | NO_EDITED |
| `FEV_V_TM_C_01.rtz` | `0x50D3` | NO_EDITED |
| `FEV_V_TM_S_01.rtz` | `0x6212` | NO_EDITED |
| `MI_G_01.rtz` | `0x71C6` | NO_EDITED |
| `MI_G_02.rtz` | `0x7155` | NO_EDITED |
| `MI_G_03.rtz` | `0x716F` | NO_EDITED |
| `MI_G_04.rtz` | `0x715C` | NO_EDITED |
| `MI_G_05.rtz` | `0x716F` | NO_EDITED |
| `MI_G_06.rtz` | `0x726F` | NO_EDITED |
| `MI_G_07_30.rtz` | `0x72C3` | NO_EDITED |
| `MI_G_31.rtz` | `0x6D6A` | NO_EDITED |
| `MI_G_32.rtz` | `0x6D00` | NO_EDITED |
| `MI_G_33.rtz` | `0x6D01` | NO_EDITED |
| `MI_G_34.rtz` | `0x6D35` | NO_EDITED |
| `MI_G_35.rtz` | `0x6D01` | NO_EDITED |
| `MI_G_36.rtz` | `0x6CDC` | NO_EDITED |
| `MI_G_37.rtz` | `0x6CDC` | NO_EDITED |
| `MI_G_38.rtz` | `0x6D01` | NO_EDITED |
| `MI_G_39.rtz` | `0x6D13` | NO_EDITED |
| `MI_G_40.rtz` | `0x6DA3` | NO_EDITED |
| `MI_G_LOV.rtz` | `0x73FC` | NO_EDITED |
| `sc1000.rtz` | `0x367C` | NO_EDITED |
| `worldmap.rtz` | `0x1FE4` | NO_EDITED |

## staff

| File | Offset | Status |
|---|---|---|
| `staff.rtz` | — | NO_CARACTER |

## system

| File | Offset | Status |
|---|---|---|
| `avatar_list.rtz` | — | NO_CARACTER |
| `avatar_main.rtz` | — | NO_CARACTER |
| `chara_info.rtz` | — | NO_CARACTER |
| `chara_list.rtz` | — | NO_CARACTER |
| `choice.rtz` | — | NO_CARACTER |
| `collection.rtz` | `0xA137` | not set |
| `commu_list.rtz` | — | NO_CARACTER |
| `commu_main.rtz` | `0x0FC9` | not set |
| `commu_menu.rtz` | — | NO_CARACTER |
| `custom_clan.rtz` | `0x0DEA` | not set |
| `custom_icon.rtz` | — | NO_CARACTER |
| `custom_main.rtz` | — | NO_CARACTER |
| `custom_menu.rtz` | — | NO_CARACTER |
| `custom_recipe.rtz` | `0xAE09` | not set |
| `custom_recipe_menu.rtz` | `0x0E81` | not set |
| `custom_xmenu.rtz` | `0x2FD6` | not set |
| `deck_list.rtz` | — | NO_CARACTER |
| `deck_main.rtz` | — | NO_CARACTER |
| `difficulty.rtz` | `0x811D` | not set |
| `fighters_card.rtz` | — | NO_CARACTER |
| `fspace_list.rtz` | — | NO_CARACTER |
| `fspace_main.rtz` | — | NO_CARACTER |
| `fspace_menu.rtz` | — | NO_CARACTER |
| `get_list.rtz` | `0x9209` | not set |
| `hap_event.rtz` | — | NO_CARACTER |
| `main_bg.rtz` | — | NO_CARACTER |
| `mes_win.rtz` | — | NO_CARACTER |
| `mission_list.rtz` | — | NO_CARACTER |
| `mission_main.rtz` | — | NO_CARACTER |
| `note_menu.rtz` | — | NO_CARACTER |
| `opp_list.rtz` | — | NO_CARACTER |
| `option.rtz` | `0xABDD` | not set |
| `option_menu.rtz` | — | NO_CARACTER |
| `passing_clan.rtz` | `0x8841` | not set |
| `passing_list.rtz` | — | NO_CARACTER |
| `passing_main.rtz` | — | NO_CARACTER |
| `passing_menu.rtz` | — | NO_CARACTER |
| `password.rtz` | — | NO_CARACTER |
| `pl_menu.rtz` | — | NO_CARACTER |
| `pl_select.rtz` | — | NO_CARACTER |
| `playmat_main.rtz` | — | NO_CARACTER |
| `playmat_sub.rtz` | — | NO_CARACTER |
| `pre_commu.rtz` | — | NO_CARACTER |
| `quest_comp.rtz` | — | NO_CARACTER |
| `quest_list.rtz` | — | NO_CARACTER |
| `quest_main.rtz` | — | NO_CARACTER |
| `regu_list.rtz` | — | NO_CARACTER |
| `schema.rtz` | — | NO_CARACTER |
| `sel_episode.rtz` | — | NO_CARACTER |
| `setting_list.rtz` | — | NO_CARACTER |
| `shop.rtz` | `0xB847` | not set |
| `shop_get.rtz` | — | NO_CARACTER |
| `shop_list.rtz` | — | NO_CARACTER |
| `shop_menu.rtz` | — | NO_CARACTER |
| `sleeve_main.rtz` | — | NO_CARACTER |
| `sleeve_sub.rtz` | — | NO_CARACTER |
| `standup.rtz` | `0x8CCD` | not set |
| `sub_bg.rtz` | — | NO_CARACTER |
| `sub_ev_btn.rtz` | — | NO_CARACTER |
| `sys_dummy.rtz` | — | NO_CARACTER |
| `tournament.rtz` | — | NO_CARACTER |
| `tuto.rtz` | — | NO_CARACTER |
| `v_select.rtz` | — | NO_CARACTER |
| `wmap_main.rtz` | — | NO_CARACTER |
| `wmap_sub.rtz` | — | NO_CARACTER |

## title

| File | Offset | Status |
|---|---|---|
| `ci.rtz` | — | NO_CARACTER |
| `ti.rtz` | — | NO_CARACTER |
