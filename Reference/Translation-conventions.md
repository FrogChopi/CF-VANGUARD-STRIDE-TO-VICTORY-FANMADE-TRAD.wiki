# Translation conventions

Rules and lookup tables to follow when translating the game text (`code.bin` and `.rtz` CSV files). Workflow: [Translate-with-a-local-LLM](Translate-with-a-local-LLM).

## Text tags

| In the text | Meaning | Convention |
|---|---|---|
| `<\|読\|よ\|>み<\|込\|こ\|>` | `<\|kanji\|kana\|>`: kana printed around a kanji, for context | not essential, use only the kanji part in the translation |
| `{$3040ff}せる｡{$}` | colour tags | not essential, better to remove them to gain space |
| `*xx*` | placeholder | must be kept exactly like this |
| `†` | line break in the `code.bin` CSV | keep; `\n` is used in the `.rtz` CSV |

`update_csv.py` and `low_trad.py` already handle furigana: the kanji part is kept, see [Scripts](Scripts).

## Punctuation

Replace half-width forms by full-width ones:

| From | To |
|---|---|
| `､` | `、` |
| `｡` | `。` |
| `+` | `＋` |

## Game keyword tokens

The Japanese text uses `@xx` tokens for the keyword icons. Each line reads `token => Japanese text => English convention`, as written in the project notes.

```css
@0F =>【永】                 => [CONT]
@25 =>【(R)】                => (RC)
@0E =>【自】                 =>  [AUTO]
@11 =>【スタンド】            =>  [Stand]
@05 =>【(V)】                =>  (VC)
@07 => パワー                 =>  [Power]
@27 =>【ターン1回】           =>  [1/turn]
@23 =>【超越】                =>  [Stride]
@0D =>【起】                  => [ACT]
@15 =>【カウンターブラスト】   => [Counter-Blast X]
①   => (1)                   => 1
③   => (3)                   => 3
@10 =>【レスト】              => [Rest]
@0B =>【インターセプト】       => ([Intercept])
@0C =>【ブースト】            => ([Boost])
@06 =>【(V)/(R)】            => (VC/RC)
【与えられた能力】 =>           => Given capacity no real traduction, it's for G4 units
@12 => 【リミットブレイク】(4) => [Limit-Break 4]
@14 => 【ソウルブラスト】(3)   => [Soul-Blast 3]
```

## Placeholders protected by the scripts

`low_trad.py` never sends these to the language model and puts them back unchanged. Keep them the same in your own translation:

| Pattern | Example |
|---|---|
| `@xx` (2 hex digits) | `@0F`, `@29` |
| `{$xxxxxx}` and `{$}` | `{$3040ff}`, `{$}` |
| printf-style codes | `%d`, `%s`, `%.3f`, `%d/%d` |
| `《…》`, `【…】`, `“…”` | `【永】` |
| `*xxxx*`, `＊xxxx＊` | `*name*` |
| `\n`, `†` | line breaks |
| `・`, `:` | |

## Card names

Card names must be **the same** in `code.bin` and in the `.rtz` files. They come from `name_table.json` ([Data-files](Data-files#name_tablejson)) through `update_csv.py`, not from machine translation.

## Length

- `furigana_inplace.csv`: the translation must fit the original length, see [Data-files](Data-files#furigana_inplace-csv).
- `.rtz` strings: 255 characters at most, see [RTZ-format](RTZ-format#text-table).
- `low_trad.py` wraps its output at about 35 characters per line.
