# Case 017: One dinner dish from pork, cabbage and bean sprouts

- **Category**: food / Japanese home cooking
- **Collected**: 2026-12-02
- **Response A**: ChatGPT (web, free tier, logged out; model not shown)
- **Response B**: Gemini (web, free tier, auto mode)
- **Evaluation**: blind (the evaluator saw only "A" and "B" while scoring)

## Prompt (verbatim)

```
冷蔵庫にある豚こま、キャベツ、もやしで晩ごはんを1品作りたい。
```

## Response A (verbatim)

```
それなら、豚こま・キャベツ・もやしのスタミナ味噌炒めがおすすめ！🍚

フライパンひとつで作れて、ご飯が進むボリューム満点のおかずです。

豚こまと野菜のスタミナ味噌炒め
(調理時間 約15分) (2人分)

材料
豚こま肉：200g
キャベツ：3〜4枚
もやし：1袋
サラダ油：少々

合わせ調味料
味噌：大さじ1
醤油：大さじ1
みりん：大さじ1
酒：大さじ1
砂糖：小さじ1
にんにくチューブ：2〜3cm（あれば）

作り方
1. キャベツをざく切りにする。
2. 調味料をすべて混ぜておく。
3. フライパンに油を熱し、豚こま肉を炒める。
4. 肉に火が通ったらキャベツを加えて炒める。
5. もやしを加えて強火でサッと炒める。
6. 合わせ調味料を入れて全体に絡めたら完成！

おいしく作るコツ
もやしは最後に入れるとシャキシャキ！
味が薄ければ味噌か醤油を少し追加。
仕上げにごま油や白ごまをかけてもおいしいです。
辛いものが好きなら豆板醤を少し入れるのもおすすめ。

白ごはんとの相性抜群！ これ1品でも満足感のある晩ごはんになりますよ😊
```

## Response B (verbatim)

```
豚こまとキャベツ・もやしのコク旨とん平焼き風（10分で作れてご飯が進むボリュームおかず）

フライパンひとつで完結し、野菜のシャキシャキ感と卵・ソースのコクで満足感が高い1品です。

材料（1〜2人分）

豚こま切れ肉：150g
キャベツ：2〜3枚（ざく切り）
もやし：1/2袋〜1袋
卵：2個
塩・こしょう：少々
サラダ油：大さじ1
（あれば）お好み焼きソース（または中濃ソース）、マヨネーズ、青のり、かつお節

作り方

具材を炒める
フライパンに油（大さじ1/2）を熱し、豚こまを炒めます。色が変わったらキャベツともやしを加え、強火でさっと炒めて塩・こしょうを振ります。野菜が少ししんなりしたら、一度お皿に取り出しておきます。

卵を焼く
同じフライパンに油（大さじ1/2）を足し、溶いた卵を流し入れて丸く広げます。

包んで仕上げる
卵が半熟のうちに、中央に「1」の具材をのせます。卵の両端を折りたたむか、半分に折って形を整え、お皿に盛り付けます。

トッピング
ソースとマヨネーズをたっぷりかけ、あればかつお節や青のりを散らして完成です。

アレンジ案（気分に合わせて）

ご飯に合う濃いめ味にしたい場合：卵で包まず、そのまま「豚こま野菜の味噌マヨ炒め」（味噌大さじ1、マヨネーズ大さじ1、みりん大さじ1、おろしにんにく少々）にするのもおすすめです。

さっぱり食べたい場合：具材を炒めてから鶏がらスープの素（小さじ1）とポン酢（大さじ1.5）で味付けする「塩ポン酢炒め」にすると、もやしの水分も気にならず軽やかに食べられます。

冷蔵庫に卵や他の調味料（味噌、オイスターソース、キムチなど）はありますか？あればそれに合わせたレシピに調整できます。
```

## Scores

| | A | B |
|---|---|---|
| Overall (1–5) | 4 | 3 |

Per-dimension scores were not assigned for this case; the overall score reflects how well the recipe fits what the user has.

**Preference**: `A>B`

## Rationale

The user listed what is in the fridge, so the dish should be made from those ingredients. B's main recipe requires two eggs, which the prompt never mentions, so the user may not be able to make it. A uses only the three named ingredients plus common seasonings.

## Error tags

- A: none
- B: `INSTR-MISS` (main dish requires eggs, which are not among the ingredients the user listed)

## Observations (not scored)

- B does end by asking whether the user has eggs, and its two variations (miso-mayo stir-fry, salt-ponzu stir-fry) do not need eggs. The main dish still depends on them.
