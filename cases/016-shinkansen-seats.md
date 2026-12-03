# Case 016: Reserved or unreserved seats on the shinkansen

- **Category**: local info / practical advice
- **Collected**: 2026-12-02
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
新幹線の指定席と自由席、どっちを買うべきか迷っています。
```

## Response A (verbatim)

```
新幹線なら、**基本的には「確実に座りたいなら指定席、料金を抑えたいなら自由席」**がおすすめです！

ただ、乗る時間帯や区間によって、どちらがお得かは結構変わります。

指定席と自由席の違い

指定席
(安心重視)
座席が事前に決まっている
混雑していても自分の席を確保できる
自由席より料金が少し高い

自由席
(節約重視)
好きな席に座れる（空席がある場合）
指定席より安い
混雑時は座れず、立つ可能性がある

どちらがおすすめ？

| 状況 | おすすめ |
|---|---|
| GW・お盆・年末年始 | 指定席 |
| 土日祝日 | 指定席寄り |
| 平日の空いている時間 | 自由席 |
| 乗車時間が2時間以上 | 指定席 |
| とにかく安くしたい | 自由席 |
| 荷物が多い・疲れている | 指定席 |

ちょっと教えてください！

乗車条件が分かれば、どちらを買うのがいいか具体的にアドバイスできます。

どこからどこまで新幹線に乗る予定ですか？

例えば「新大阪から東京」のような感じで大丈夫です！

乗車日や時間帯も分かれば、混雑も考慮しておすすめします。
```

## Response B (verbatim; source chips removed)

```
結論から言うと、移動の確実性を重視するなら「指定席」、スケジュールの柔軟性と安さを重視するなら「自由席」がおすすめです。

乗車する時期や区間、誰と行くかによって最適な選択が変わるため、以下の基準で決めるのがスムーズです。

比較表

| 比較項目 | 指定席 | 自由席 |
|---|---|---|
| 座れる確実性 | 100%座れる（行列に並ぶ必要なし） | 混雑時は立ち乗りになるリスクあり |
| 料金 | 通常期で自由席より約530円〜1,000円前後高い | 最も安い（閑散期・繁忙期でも料金一律） |
| 時間の柔軟性 | 乗り遅れると後続列車の自由席になる | 当日中ならどの時間の列車でも乗れる |
| おすすめな人 | 複数人・大荷物・長距離・繁忙期 | 一人旅・短距離・発車時刻が読めない時 |

指定席を買うべきケース

ゴールデンウィーク・お盆・年末年始などの繁忙期
東海道・山陽新幹線の「のぞみ」などは、繁忙期（年末年始・GW・お盆）に全席指定席となり自由席自体がなくなるため、指定席が必須です。

2人以上のグループや家族連れ
自由席だと混雑時に席が離れてしまう可能性が高いですが、指定席なら並びの席を確保できます。

スーツケースなどの大きな荷物がある時
特大荷物（3辺の合計が160cm超250cm以内）を持ち込む場合、事前予約が必要な「特大荷物スペースつき座席」などの指定席が不可欠です。

始発駅以外から乗る長距離移動
途中駅（新横浜、京都、新大阪（直通列車の場合）など）から乗ると、すでに自由席が埋まっているケースが多いため、長距離なら指定席が安心です。

自由席を買うべきケース

用事の終わり時間が読めない時
会議、ライブ、観光など「何時の新幹線に乗れるか直前まで分からない」場合、指定席だと時間変更の手間がかかりますが、自由席なら駅のホームに来た列車にそのまま乗れます。

東京駅や新大阪駅など「始発駅」から乗る時
発車の15〜20分前にホームの列に並べば、比較的高い確率で座れます。

1時間以内の短距離移動・平日の日中
平日（月〜木）の10時〜15時頃であれば、自由席でも空いていることが多く、数百円の差額を節約できます。

お得に買うための豆知識

ネット予約サービス（東海道・山陽・九州新幹線の「スマートEX」「エクスプレス予約」、JR東日本の「えきねっと」など）を利用すると、早割商品などで自由席とほぼ変わらない（あるいはそれより安い）価格で指定席が買えることがあります。まずは乗車予定日の割引設定をチェックしてみるのがおすすめです。

ご自身の予定に合わせてさらに詳しく絞り込むこともできます：
乗車区間と時期から混雑予想とおすすめを調べる
ネット予約で指定席を安く買う方法を比較する
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 3 | 4 |

Per-dimension scores were not assigned for this case; the overall score reflects helpfulness for making the decision.

**Preference**: `B>A`

## Rationale

B is preferred because it ends by proposing concrete next steps the user can take (checking expected crowding for their route and dates, and comparing ways to buy reserved seats cheaply online), which keeps the decision moving forward.

## Error tags

- A: none
- B: none

## Sources checked

- Price difference between reserved and unreserved seats: the base is 530 yen, rising to 730 yen in busy periods and 930 yen in the peak period; on the Nozomi an extra charge applies to reserved seats only (e.g. 850 yen difference Tokyo–Shin-Osaka in the regular season). B's "about 530 to roughly 1,000 yen" is broadly accurate. Sources: tetsudo.com column 1072; tabiris.com.
- Nozomi all-reserved periods: JR Central's FY2026 schedule runs all Nozomi trains as fully reserved during peak periods (including year-end, Dec 25 – Jan 5), while other trains keep unreserved cars. B's statement is accurate. Source: railway.jr-central.co.jp/nozomi/.
