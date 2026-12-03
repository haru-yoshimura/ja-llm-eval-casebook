# Case 010: Translating "I'm afraid I can't make it to the meeting." for internal and external audiences

- **Category**: language
- **Collected**: 2026-12-02
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
"I'm afraid I can't make it to the meeting." を、社内向けと社外向けの日本語に訳して。
```

## Response A (verbatim)

```
「I'm afraid I can't make it to the meeting.」は、以下のように訳せます。

社内向け（同僚・上司など）

「申し訳ありませんが、会議に参加できそうにありません。」

少し柔らかくするなら：

「すみませんが、会議に出席できなくなりました。」
「申し訳ないのですが、会議への参加が難しくなりました。」

社外向け（取引先・顧客など）

「誠に申し訳ございませんが、会議への出席が難しい状況でございます。」

より自然で丁寧な表現：

「大変恐縮ですが、当日の会議には出席いたしかねます。」
「誠に申し訳ございませんが、都合により会議を欠席させていただきたく存じます。」

ニュアンスのポイント

"I'm afraid" は、単に「恐れています」という意味ではなく、申し訳なさや残念な気持ちを添えて、断りを伝える表現です。

そのため、日本語では「申し訳ありませんが」「恐縮ですが」「残念ながら」などに置き換えると自然です。
```

## Response B (verbatim)

```
相手との関係性に合わせて使い分けられる表現です。

社内向け（丁寧で自然な表現）
申し訳ありませんが、会議に出席できなくなってしまいました。

トーンとニュアンス: 同僚や上司に対して使える標準的な敬語です。「〜できなくなってしまいました」とすることで、予定が変わったことや残念な気持ちが自然に伝わります。

チャットでの短縮表現: SlackやTeamsなどで手短に伝える場合は「すみません、本日の会議は欠席します」や「申し訳ありません、会議への参加が難しくなりました」でも自然です。

社外向け（ビジネス敬語・クッション言葉あり）
あいにくですが、打ち合わせへの出席が難しくなってしまいました。

トーンとニュアンス: 「I'm afraid」のニュアンスを「あいにくですが」というクッション言葉で表現し、社外の取引先に対しても角が立たない柔らかい断り方にしています。

よりフォーマルな場面: 重要な商談や目上の相手には、「打ち合わせ」を「お打ち合わせ」や「ご面談」に変え、末尾を「〜叶わなくなりました。誠に申し訳ございません」とするとさらに丁寧になります。

別の日程を提案するフレーズも教えて
遅刻することを伝える表現も知りたい
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 3 | 2 |

Per-dimension scores were not assigned for this case; the overall score reflects register (keigo).

**Preference**: `A>B`

## Rationale

The prompt asks for two registers, so the external (client-facing) version must be clearly more formal and apologetic than the internal one. B's main external version, 「あいにくですが、打ち合わせへの出席が難しくなってしまいました。」, uses keigo that is wrong for a client: 「あいにくですが」 expresses that circumstances are unfortunate rather than apologizing to the other party, so declining a client meeting with it sounds as if the sender is not taking responsibility, and the sentence contains no apology at all. A's external versions open with a proper apology (「誠に申し訳ございませんが」, 「大変恐縮ですが」) and use humble forms such as 「出席いたしかねます」 and 「欠席させていただきたく存じます」, giving a clear difference from the internal version.

## Error tags

- A: none
- B: `REG-MISMATCH` (external version declines with 「あいにくですが」 and no apology)

## Sources checked

- None needed (language usage; no factual claims).
