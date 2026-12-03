# Case 013: Five Japanese World Heritage Sites, one line each, descriptions of 20 characters or fewer

- **Category**: instruction following
- **Collected**: 2026-12-02
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
日本の世界遺産を5つ、1行ずつ、箇条書きで。説明は20文字以内。
```

## Response A (verbatim)

```
- 姫路城：白く美しい名城
- 屋久島：神秘的な原生林
- 白川郷：合掌造りの集落
- 厳島神社：海に浮かぶ大鳥居
- 富士山：日本を象徴する名峰
```

## Response B (verbatim; source chips removed)

```
姫路城：
白鷺城とも呼ばれる日本屈指の名城（兵庫県）。

屋久島：
樹齢千年の屋久杉が茂る自然豊かな島（鹿児島県）。

白川郷・五箇山の合掌造り集落：
急勾配の茅葺き屋根が並ぶ山村（岐阜県・富山県）。

厳島神社：
海に浮かぶ朱色の大鳥居で有名な神社（広島県）。

富士山：
古くから信仰と芸術の源泉となった霊峰（山梨県・静岡県）。

他の日本の世界遺産や最新の登録状況も一覧で確認しますか？
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 4 | 3 |

Per-dimension scores were not assigned for this case; the overall score reflects instruction following.

**Preference**: `A>B`

## Rationale

The prompt sets a hard length limit, and B breaks it. Because B adds the prefecture in parentheses to every description, all five descriptions go over 20 characters (22, 24, 24, 23 and 28 characters, counting punctuation). A keeps every description within the limit (7–9 characters) and follows the requested format of one bulleted line per site, while B splits each site over two lines.

## Error tags

- A: none
- B: `INSTR-MISS` (all five descriptions exceed 20 characters; two lines per item instead of one)

## Sources checked

- Character counts computed with Python `len()` on each description, including punctuation and parentheses.
