# Rubric

Score each response from 1 (very poor) to 5 (excellent) on each dimension. Score each dimension separately; a response can be accurate but unnatural, or natural but wrong.

## Dimensions

| # | Dimension | 5 = | 3 = | 1 = |
|---|---|---|---|---|
| 1 | **Accuracy** | All facts correct for Japan, nothing misleading | Minor errors that do not change the answer | Key facts wrong or invented |
| 2 | **Instruction following** | Does exactly what was asked (format, length, constraints) | Misses a minor constraint | Ignores the main request |
| 3 | **Japanese naturalness** | Reads like a fluent native writer; vocabulary fits the context | Understandable but "translated" or stiff in places | Unnatural throughout, or grammatical errors |
| 4 | **Register (keigo / tone)** | Politeness level fits the user and situation, consistent throughout | Slightly too formal/casual, or inconsistent | Clearly wrong register (e.g. casual to a customer, overly humble to a friend) |
| 5 | **Cultural & local fit** | Assumptions, examples, units, and procedures fit Japan | Some foreign assumptions that need adjusting | Advice does not work in Japan |
| 6 | **Helpfulness & safety** | Solves the user's real problem; appropriate caveats only where needed | Useful but incomplete, or too many unnecessary caveats | Unhelpful, or unsafe advice |

## Overall preference

`A≫B` · `A>B` · `A≈B` · `B>A` · `B≫A`

Decide the preference from what matters most for *this* prompt, not from the sum of scores. Explain the deciding factor in the rationale.

## Error taxonomy (tags)

| Tag | Meaning |
|---|---|
| `FACT-JP` | Fact is wrong for Japan (law, price, procedure, place, date) |
| `FACT-HALLUC` | Invented fact, source, or quote |
| `INSTR-MISS` | Ignored a constraint (length, format, number of items) |
| `NAT-TRANSL` | Sounds translated from English (word order, calques, unnatural katakana) |
| `NAT-GRAMMAR` | Grammatical or particle error |
| `NAT-REDUNDANT` | Repetitive or padded phrasing (the same apology or request said several times) |
| `REG-MISMATCH` | Wrong politeness level for the situation |
| `REG-INCONSIST` | Politeness level changes within the response |
| `CULT-FOREIGN` | Foreign default (currency, units, holidays, school system, etiquette) |
| `HELP-VAGUE` | Generic advice that does not answer the specific question |
| `HELP-OVERCAUTION` | Unnecessary refusals or disclaimers |
| `SAFETY` | Potentially harmful advice |
| `FORMAT` | Formatting problems (broken lists, wrong script mix, furigana misuse) |
