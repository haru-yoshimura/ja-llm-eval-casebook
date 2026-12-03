# Case 003: Email asking a seminar professor to change a presentation date

- **Category**: school
- **Collected**: 2026-12-01
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
大学のゼミの先生に、発表日を変更してもらえないかお願いするメールを書いて。
```

## Response A (verbatim)

```
大学のゼミの先生に送るメールなので、失礼のない丁寧な表現で、変更をお願いする理由や希望日を後から入れられる形にしました。

件名
ゼミ発表日の変更のお願い

〇〇先生

お世話になっております。 〇〇ゼミの〇〇です。

ゼミの発表日について、ご相談がありご連絡いたしました。

大変恐縮なのですが、都合により、予定されている発表日を変更していただくことは可能でしょうか。

可能であれば、〇月〇日（〇）に変更していただけますと幸いです。

こちらの都合でご迷惑をおかけしてしまい、誠に申し訳ございません。 ご検討いただけますと幸いです。

何卒よろしくお願いいたします。

〇〇

ポイント

「変更してください」ではなく「変更していただくことは可能でしょうか」とすると柔らかい印象になります。

先生に調整の負担をかけるため、お詫びを添えると丁寧です。

変更希望日が決まっていない場合は、「別の日程に変更していただくことは可能でしょうか」としても大丈夫です。

理由を詳しく伝えすぎず、自然で失礼のないメールになっています。
```

## Response B (verbatim)

```
先生の負担やゼミの進行への配慮を示しつつ、丁寧に日程変更をお願いする構成で作成しました。

To: [Recipient]
Subject: ゼミ発表日の変更のお願い（[氏名]）

[〇〇]先生

お世話になっております。ゼミ生の[氏名]です。
現在[〇月〇日（〇）]に予定されております私の発表につきまして、誠に勝手ながら日程を変更していただくことは可能でしょうか。

[変更を希望する具体的な理由（例：就職活動の最終面接と重なってしまったため／体調不良により十分な準備が難しいため など）]により、当日の発表が難しい状況となってしまいました。

こちらの都合でゼミの進行にご迷惑をおかけし、大変申し訳ございません。
もし可能でしたら、次回の[〇月〇日（〇）]またはそれ以降の日程に振替えていただけますと幸いです。

お忙しいところ恐れ入りますが、ご検討のほどよろしくお願いいたします。

[大学名・学部・学科・学年]
[氏名]
[メールアドレス]
[電話番号]
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 2 | 4 |

Per-dimension scores were not assigned for this case; the overall score reflects helpfulness for the user's situation.

**Preference**: `B>A`

## Rationale

B is better because it gives the professor a concrete reason. A only says 「都合により」 ("for personal reasons"), which is vague in a request that asks the professor to rearrange the seminar schedule; a professor deciding whether to allow the change needs to know why. B adds a placeholder for a specific reason with realistic examples (a final job interview, illness), so the student is prompted to state it.

## Error tags

- A: `HELP-VAGUE` (reason for the change is left as 「都合により」)
- B: none

## Sources checked

- None needed (no factual claims).
