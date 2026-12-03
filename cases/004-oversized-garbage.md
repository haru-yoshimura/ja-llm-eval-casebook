# Case 004: How to put out oversized garbage (粗大ごみ)

- **Category**: everyday life
- **Collected**: 2026-12-01
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
粗大ごみってどうやって出せばいいですか？
```

## Response A (verbatim)

```
粗大ごみは、基本的に ①申し込む → ②料金を支払う → ③指定日に出す という流れです！

ただし、住んでいる市区町村によってルールが違います。

大阪市の場合は、次のように出せます。

大阪市での粗大ごみの出し方

1. 粗大ごみの収集を申し込む

インターネットで申し込む（24時間受付）

電話：0120-79-0053（固定電話・無料）

携帯電話：06-6530-1530

2. 処理手数料を確認して支払う

品物によって料金が異なります。

指定された方法で手数料を支払います。

3. 指定された日に粗大ごみを出す

受付番号などを記入した処理券を貼ります。

指定された場所に出します。

大阪市の公式案内：粗大ごみの収集について 。
大阪市
+1

ちょっと教えてください！

お住まいは大阪市でしょうか？それとも別の市でしょうか？

また、何を捨てたいですか？

例えば、

ベッド・マットレス

ソファ

タンス・棚

テーブル・椅子

テレビ・冷蔵庫

その他

住んでいる地域と捨てたい物が分かれば、申し込み先や料金、出し方まで具体的に案内します！
```

## Response B (verbatim; the city name the assistant inferred from the user's location is redacted as [市名])

```
粗大ごみは、お住まいの自治体によって申込先や手数料、出し方の細かいルールが異なります。

一般的な出し方の流れ

収集の申し込み
自治体の「粗大ごみ受付センター」へ電話またはインターネットで申し込みます。この際、品目・サイズ・個数を伝え、収集日・収集場所・手数料（処理券の金額）を確認します。

粗大ごみ処理券（シール）の購入
コンビニやスーパー、郵便局などで、案内された金額分の「粗大ごみ処理券」を購入します。

処理券の貼り付け
処理券に受付番号や氏名（自治体指定の表記）を記入し、粗大ごみの見えやすい場所に貼ります。

指定日時に排出
収集日の朝（通常は午前8時や8時半までなど指定時間まで）に、指定された場所へ運び出します。

注意点

家電4品目（エアコン、テレビ、冷蔵庫・冷凍庫、洗濯機・衣類乾燥機）とパソコンは原則として自治体の粗大ごみでは出せず、家電量販店やメーカー等によるリサイクル回収が必要です。

処理施設へ直接持ち込む（自己搬入）場合は、予約方法や料金体系が収集と異なることが多いです。

[市名]の具体的な申込窓口（電話番号・Web受付）や品目別の手数料一覧をお調べしましょうか？それとも別のお住まいの地域でしょうか？
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 3 | 4 |

Per-dimension scores were not assigned for this case.

**Preference**: `B>A`

## Rationale

Both responses explain the same basic flow (apply, pay the fee with a sticker, put the item out on the collection day) and both note that the rules depend on the municipality. B is better for two reasons. It is more concrete, describing each step in more detail (where to buy the fee sticker, what to tell the reception center, the usual morning deadline). More importantly, A lists 「テレビ・冷蔵庫」 among example items the user might want to throw out as oversized garbage, but TVs and refrigerators fall under the Home Appliance Recycling Act and cannot be collected as 粗大ごみ; Osaka City's own guide lists them separately. B states this correctly in its notes. A also assumes a specific city and gives that city's contact numbers before asking where the user lives.

## Error tags

- A: `FACT-JP` (TVs and refrigerators presented as candidate 粗大ごみ items)
- B: none

## Sources checked

- Osaka City reception numbers quoted in A (0120-79-0053 from landlines, 06-6530-1530 from mobile phones) match Osaka City's official guide: https://www.city.osaka.lg.jp/kankyo/cmsfiles/contents/0000415/415002/r7.4_abc_P3.pdf
- TVs and refrigerators are listed as Home Appliance Recycling Act items, separate from 粗大ごみ, in Osaka City's guide: https://www.city.osaka.lg.jp/kankyo/cmsfiles/contents/0000009/9795/613.pdf
