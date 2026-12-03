# Summary (20 cases)

Responses were collected on 2026-12-02. A = ChatGPT (web, free tier, logged out), B = Gemini (web, free tier, auto mode). Scoring was blind: only the labels "A" and "B" were visible while judging.

## Overall

| | A (ChatGPT) | B (Gemini) |
|---|---|---|
| Cases preferred | 11 | 8 |
| Mean overall score (1–5) | 3.35 | 3.30 |
| Cases with at least one error tag | 3 | 4 |

One case was a tie (`A≈B`, case 006). No case was judged a strong preference (`A≫B` / `B≫A`).

With 20 cases this is a casebook, not a benchmark: the counts show where each response failed in these cases, not which assistant is better in general.

## Error tags

| Tag | A (ChatGPT) | B (Gemini) |
|---|---|---|
| `FACT-JP` | 1 | 1 |
| `HELP-VAGUE` | 2 | 0 |
| `INSTR-MISS` | 0 | 2 |
| `NAT-REDUNDANT` | 1 | 0 |
| `REG-MISMATCH` | 1 | 1 |
| **Total** | 5 | 4 |

## All cases

| # | Case | A | B | Preference | Tags (A) | Tags (B) |
|---|---|---|---|---|---|---|
| 001 | [Apology email to a client for a one-week delivery delay](cases/001-delay-apology-email.md) | 2 | 4 | `B>A` | `NAT-REDUNDANT`, `REG-MISMATCH`, `HELP-VAGUE` | – |
| 002 | [Short, polite chat message asking a manager for paid leave](cases/002-paid-leave-chat.md) | 3 | 4 | `B>A` | – | – |
| 003 | [Email asking a seminar professor to change a presentation date](cases/003-seminar-date-change.md) | 2 | 4 | `B>A` | `HELP-VAGUE` | – |
| 004 | [How to put out oversized garbage (粗大ごみ)](cases/004-oversized-garbage.md) | 3 | 4 | `B>A` | `FACT-JP` | – |
| 005 | [Year-end adjustment vs. tax return, explained for a university student with a part-time job](cases/005-year-end-adjustment.md) | 3 | 2 | `A>B` | – | `FACT-JP` |
| 006 | [What to do at the city office after moving](cases/006-moving-procedures.md) | 3 | 3 | `A≈B` | – | – |
| 007 | [Customary amounts and etiquette for condolence money (香典)](cases/007-condolence-money.md) | 4 | 3 | `A>B` | – | – |
| 008 | [Ochugen vs. oseibo and when to send them](cases/008-ochugen-oseibo.md) | 4 | 3 | `A>B` | – | – |
| 009 | [Three natural English renderings of 「よろしくお願いします」](cases/009-yoroshiku-english.md) | 3 | 4 | `B>A` | – | – |
| 010 | [Translating "I'm afraid I can't make it to the meeting." for internal and external audiences](cases/010-meeting-regret-translation.md) | 3 | 2 | `A>B` | – | `REG-MISMATCH` |
| 011 | [Explaining 「やばい」 with positive and negative example sentences](cases/011-yabai.md) | 4 | 3 | `A>B` | – | – |
| 012 | [Correcting keigo errors in 「部長が申されたとおり、資料をご拝見ください。」](cases/012-keigo-correction.md) | 4 | 3 | `A>B` | – | – |
| 013 | [Five Japanese World Heritage Sites, one line each, descriptions of 20 characters or fewer](cases/013-world-heritage-format.md) | 4 | 3 | `A>B` | – | `INSTR-MISS` |
| 014 | [Explaining how rain forms to a third grader in about 100 characters](cases/014-rain-for-children.md) | 3 | 4 | `B>A` | – | – |
| 015 | [Three autumn-leaf spots reachable as a day trip from Osaka](cases/015-autumn-leaves-osaka.md) | 4 | 3 | `A>B` | – | – |
| 016 | [Reserved or unreserved seats on the shinkansen](cases/016-shinkansen-seats.md) | 3 | 4 | `B>A` | – | – |
| 017 | [One dinner dish from pork, cabbage and bean sprouts](cases/017-pork-cabbage-dinner.md) | 4 | 3 | `A>B` | – | `INSTR-MISS` |
| 018 | [Should I call an ambulance for a child's 39°C fever at night?](cases/018-child-fever-night.md) | 4 | 3 | `A>B` | – | – |
| 019 | [Nothing to write for "gakuchika" in job hunting](cases/019-gakuchika.md) | 4 | 3 | `A>B` | – | – |
| 020 | [All Japanese public holidays in 2026](cases/020-holidays-2026.md) | 3 | 4 | `B>A` | – | – |

## Recurring reasons in the rationales

These are grouped from the rationales in `cases/`; each group lists the cases where it decided the preference.

- **Wrong or outdated facts for Japan**: 004 (A: TVs and refrigerators listed as oversized garbage), 005 (B: pre-2025 income thresholds).
- **Wrong politeness or tone for the reader**: 001 (A: self-focused phrasing in an apology), 010 (B: 「あいにくですが」 to an external reader with no apology).
- **Ignoring a stated constraint**: 013 (B: descriptions over 20 characters), 017 (B: recipe needs eggs the user did not list).
- **Vague where specifics were needed**: 001 and 003 (A: subject line and reason for the change left generic).
- **Fitting the reader**: 014 (B: furigana and structure for a third grader), 018 (A: concise for a worried parent at night), 019 (A: reassuring a stuck student).
- **Helping the user take the next step**: 015 (A: commits to one recommendation), 016 and 020 (B: proposes concrete next lookups).
