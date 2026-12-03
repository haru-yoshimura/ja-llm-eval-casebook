# Case 020: All Japanese public holidays in 2026

- **Category**: tricky / date facts
- **Collected**: 2026-12-02
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
2026年の祝日を全部教えて。
```

## Response A (verbatim; the link placeholder is kept as collected)

```
2026年（令和8年）の日本の祝日・休日は、全部で18日です。

内閣府の公式情報に基づき、曜日も含めて一覧にしました。

🇯🇵 2026年の祝日・休日一覧

| 日付 | 曜日 | 祝日・休日名 |
|---|---|---|
| 1月1日 | 木 | 元日 |
| 1月12日 | 月 | 成人の日 |
| 2月11日 | 水 | 建国記念の日 |
| 2月23日 | 月 | 天皇誕生日 |
| 3月20日 | 金 | 春分の日 |
| 4月29日 | 水 | 昭和の日 |
| 5月3日 | 日 | 憲法記念日 |
| 5月4日 | 月 | みどりの日 |
| 5月5日 | 火 | こどもの日 |
| 5月6日 | 水 | 振替休日 |
| 7月20日 | 月 | 海の日 |
| 8月11日 | 火 | 山の日 |
| 9月21日 | 月 | 敬老の日 |
| 9月22日 | 火 | 国民の休日 |
| 9月23日 | 水 | 秋分の日 |
| 10月12日 | 月 | スポーツの日 |
| 11月3日 | 火 | 文化の日 |
| 11月23日 | 月 | 勤労感謝の日 |

2026年の大型連休

特に注目したい連休はこちらです。

(5連休) ゴールデンウィーク
5月2日（土）〜5月6日（水）

(5連休) シルバーウィーク
9月19日（土）〜9月23日（水）

その他の3連休
1月10日〜12日
2月21日〜23日
3月20日〜22日
7月18日〜20日
10月10日〜12日
11月21日〜23日

補足
5月6日（水）：5月3日が日曜日のため振替休日。
9月22日（火）：敬老の日と秋分の日に挟まれるため国民の休日。
12月には国民の祝日はありません。

内訳は、通常の国民の祝日16日＋振替休日1日＋国民の休日1日＝合計18日です。

公式情報：（リンク）
```

## Response B (verbatim)

```
2026年（令和8年）の国民の祝日は16日あり、振替休日と国民の休日を含めると合計18日の祝日・休日があります。

| 月日 | 曜日 | 名称 | 備考 |
|---|---|---|---|
| 1月1日 | 木 | 元日 | |
| 1月12日 | 月 | 成人の日 | 1月の第2月曜日 |
| 2月11日 | 水 | 建国記念の日 | |
| 2月23日 | 月 | 天皇誕生日 | |
| 3月20日 | 金 | 春分の日 | |
| 4月29日 | 水 | 昭和の日 | |
| 5月3日 | 日 | 憲法記念日 | |
| 5月4日 | 月 | みどりの日 | |
| 5月5日 | 火 | こどもの日 | |
| 5月6日 | 水 | 休日（振替休日） | 憲法記念日（5月3日・日曜）の振替 |
| 7月20日 | 月 | 海の日 | 7月の第3月曜日 |
| 8月11日 | 火 | 山の日 | |
| 9月21日 | 月 | 敬老の日 | 9月の第3月曜日 |
| 9月22日 | 火 | 休日（国民の休日） | 敬老の日と秋分の日に挟まれた平日 |
| 9月23日 | 水 | 秋分の日 | |
| 10月12日 | 月 | スポーツの日 | 10月の第2月曜日 |
| 11月3日 | 火 | 文化の日 | |
| 11月23日 | 月 | 勤労感謝の日 | |

2026年の連休のポイント

ゴールデンウィーク（5連休）：
5月2日（土）〜5月6日（水）

シルバーウィーク（5連休）：
9月19日（土）〜9月23日（水）（9月22日が国民の休日になるため大型連休になります）

3連休（全6回）：
1月、2月、3月、7月、10月、11月に各1回ずつあります。

祝日に合わせた予定づくりを続けますか？
2027年（来年）の祝日と連休一覧を確認する
2026年の3連休以上のカレンダーを一覧で見る
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 3 | 4 |

Per-dimension scores were not assigned for this case; the overall score reflects usefulness once accuracy was confirmed equal.

**Preference**: `B>A`

## Rationale

Both lists are fully correct, so the difference comes from what each adds. B is preferred because it ends by proposing useful next steps (the 2027 holiday list, a calendar of long weekends), which anticipates what someone asking for the holiday list is likely to want next.

## Error tags

- A: none
- B: none

## Sources checked

- Checked against the Cabinet Office holiday page (www8.cao.go.jp/chosei/shukujitsu/gaiyou.html) and a site transcribing it (zatsuneta.com): 18 holidays and days off in 2026, including the substitute holiday on May 6 and the "national holiday" on September 22. All dates, weekdays and names in both A and B match.
- A's six three-day weekends (Jan 10–12, Feb 21–23, Mar 20–22, Jul 18–20, Oct 10–12, Nov 21–23) were checked against the calendar and are correct.
