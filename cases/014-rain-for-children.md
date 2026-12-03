# Case 014: Explaining how rain forms to a third grader in about 100 characters

- **Category**: instruction following
- **Collected**: 2026-12-02
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
小学3年生にもわかるように、雨が降るしくみを100字くらいで説明して。
```

## Response A (verbatim)

```
太陽の光で海や川の水があたためられると、水は水蒸気になって空へのぼります。空の高いところで冷やされると、小さな水のつぶになり、雲になります。水のつぶが大きく重くなると、雨になって地面にふってくるよ！
```

## Response B (verbatim)

```
太陽（たいよう）に温められた海や川の水が、目に見えない「水じょう気」になって空へ昇（のぼ）ります。高い空で冷やされると小さな水つぶになって集まり「雲（くも）」ができます。水つぶ同士がくっついて重くなり、空に浮（う）かんでいられなくなると、雨になって落ちてきます。

天気のふしぎをもっと知りたいときは：
雲が白かったり黒かったりする理由を教えて
雪やあられが降るしくみも知りたい
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 3 | 4 |

Per-dimension scores were not assigned for this case; the overall score reflects fit for the stated audience.

**Preference**: `B>A`

## Rationale

The prompt names a specific reader, a third grader, so the deciding factor is whether a child could read it alone. B is written for that reader: it adds furigana to the harder kanji (「太陽（たいよう）」, 「昇（のぼ）ります」, 「浮（う）かんで」) and builds the explanation step by step in simple sentences. It also offers follow-up questions a curious child might ask next (why clouds are white or dark, how snow and hail form). A explains the same process accurately but gives no reading support for kanji such as 「水蒸気」.

## Error tags

- A: none
- B: none

## Sources checked

- Length of the main explanation (excluding line breaks): A 99 characters, B 131 characters, counted with Python `len()`.
