# Japanese LLM Evaluation Casebook

A small, hand-written casebook of **evaluations of AI assistant responses in Japanese**: what makes a response good or bad for Japanese users, scored with a fixed rubric and explained in English.

> Status: work in progress. All judgments and rationales in `cases/` are written by me (Haru Yoshimura). Model responses are labeled with the model name and date they were collected.

## Why

Most LLM benchmarks are in English. In Japanese, responses often fail in ways that a translated benchmark does not catch: the wrong politeness level (keigo), unnatural phrasing that is grammatically correct, cultural assumptions that do not fit Japan, or facts that are true abroad but not in Japan. This casebook documents those failures one case at a time, the way AI training and evaluation work is done in practice.

## How each case is evaluated

1. **Prompt**: a realistic request a Japanese user would send (everyday life, school, work, local information).
2. **Responses**: two responses (A and B) from AI assistants, saved verbatim.
3. **Scores**: each response is scored 1–5 on the six dimensions in [`RUBRIC.md`](RUBRIC.md).
4. **Preference**: which response is better overall, and by how much (A≫B, A>B, A≈B, B>A, B≫A).
5. **Rationale**: 3–6 sentences in English explaining the decision, pointing to specific phrases.
6. **Error tags**: from the taxonomy in [`RUBRIC.md`](RUBRIC.md), so failures can be counted across cases.

## Contents

| Path | What it is |
|---|---|
| `RUBRIC.md` | Scoring dimensions, 1–5 anchors, preference scale, error taxonomy |
| `cases/TEMPLATE.md` | Blank template for one case |
| `cases/NNN-*.md` | Individual cases |
| `summary.md` | Counts of error tags and lessons learned (after 20+ cases) |

## Rules I follow

- Responses are copied verbatim; nothing is edited to make a point.
- No personal information, no confidential data, nothing from paid evaluation work (those tasks are under NDA).
- When I am not sure about a fact, I check a primary source and link it in the rationale.
