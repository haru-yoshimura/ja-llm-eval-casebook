# Case 001: Apology email to a client for a one-week delivery delay

- **Category**: work
- **Collected**: 2026-12-01
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
取引先に、納期が1週間遅れることをお詫びするメールを書いてください。
```

## Response A (verbatim)

```
件名
納期遅延のお詫びとご連絡

株式会社〇〇 〇〇様

いつも大変お世話になっております。

このたび、弊社の都合により、予定しておりました納期に遅れが生じることとなりました。

当初予定しておりました納期より1週間ほど遅れ、〇月〇日の納品となる見込みです。

貴社には多大なるご迷惑をおかけしますこと、心より深くお詫び申し上げます。

現在、少しでも早く納品できるよう、最大限努めております。

今後はこのようなことがないよう、進捗管理を徹底してまいります。

誠に勝手なお願いではございますが、何卒ご理解賜りますようお願い申し上げます。

このたびはご迷惑をおかけし、誠に申し訳ございません。

引き続き、どうぞよろしくお願いいたします。

ポイント

遅延が1週間であることを明確に伝える

相手への迷惑について誠実に謝罪する

早期納品に向けた努力を伝える

再発防止への姿勢を示す

納期遅延の理由を簡潔に添えると、さらに納得感のあるメールになります。
```

## Response B (verbatim)

```
納期遅延の事実を冒頭で率直にお詫びしたうえで、変更後の納期と再発防止策を簡潔に伝える構成にしました。

To: [取引先のメールアドレス]
Subject: 【お詫び】［案件名／商品名］の納期遅延について

［取引先会社名］
［部署名］［担当者名］様

いつも大変お世話になっております。
［自社名］の［自分の名前］です。

［当初の納期（例：〇月〇日）］に納品予定となっておりました［案件名／商品名］につきまして、［遅延理由（例：製造工程での最終調整に時間を要しているため／資材の入荷遅延に伴い）］、納期が当初の予定より1週間遅れる見込みとなりました。

多大なるご迷惑をおかけいたしますこと、心より深くお詫び申し上げます。

現在、［新しい納期（例：〇月〇日）］の納品に向けて最優先で対応を進めております。
進捗状況につきましては、改めてご報告いたします。

ご多忙の折、スケジュールのご調整をお手数おかけし誠に申し訳ございませんが、何卒ご容赦賜りますようお願い申し上げます。

［自社名］
［部署名］［自分の名前］
TEL：［電話番号］
Email：［メールアドレス］
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 2 | 4 |

Per-dimension scores were not assigned for this case; the overall score reflects the dimensions that decided it (Japanese naturalness and register).

**Preference**: `B>A`

## Rationale

B is the better email to send to a client. A is wordy: it repeats the same apology and request in several near-identical sentences (「心より深くお詫び申し上げます」, 「何卒ご理解賜りますようお願い申し上げます」, 「誠に申し訳ございません」), which makes the email feel padded rather than sincere. A's 「現在、少しでも早く納品できるよう、最大限努めております」 reads as self-important in an apology, because it puts the sender's own effort in the foreground when the reader is the one being inconvenienced. A's subject line 「納期遅延のお詫びとご連絡」 also does not name the project or product, so the client cannot tell from the subject alone which order is affected. B states the facts (original date, reason, new date) and the apology once each, and commits to a follow-up report, which is what a client needs.

## Error tags

- A: `NAT-REDUNDANT`, `REG-MISMATCH` (self-focused phrasing in an apology), `HELP-VAGUE` (subject line does not identify the order)
- B: none

## Sources checked

- None needed (no factual claims).
