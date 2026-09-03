# Scoring Rubric

This rubric was used to rate each complete prompt–response interaction from the Chapter 7 CPU Scheduling reading session.

**Scale.** 1.0 = low, 2.0 = moderate, 3.0 = high. Intermediate values (for example 2.7 or 2.95) are allowed.

**Unit of rating.** Score the full exchange: the reader’s `Note:` / `Question:` / request *and* the AI reply together.

**Dimensions.**

| Dimension | What to judge |
|---|---|
| Clarity | Is the reply well organized, readable, and easy to follow? |
| Accuracy | Is the technical content consistent with Chapter 7 of *Operating Systems: Three Easy Pieces* (FIFO, SJF, STCF, Round Robin, metrics, assumptions)? |
| Insight | Does the reply add useful explanation, a precise distinction, or a helpful analogy rather than only restating the prompt? |
| Bloom alignment | Does the reply operate at the cognitive level the prompt asked for (remember / understand / apply / analyze / evaluate / create)? |
| Engagement | Does the reply support continued reading—responsive tone, useful structure, invitation to the next step? |

Do not reward length by itself. A short, correct, well-aimed reply can score high.

---

## How the jury used the rubric

Four models scored all 29 interactions independently on 6 July 2026:

- SuperGrok 4
- ChatGPT 5.5 High
- Gemini 3.5 Flash
- Claude Sonnet Medium

Each model received the same instruction: rate the five dimensions on the 1.0–3.0 scale and give a brief justification.

A computing-education colleague then scored six of the fourteen pairs reported in the paper, using this same rubric.

Numeric results are not stored in this file. They are in:

- `evaluation/scores-29-pairs.csv`
- `evaluation/scores-14-pairs.csv`
- `evaluation/human-ratings-6-pairs.csv`

---

## The six human-checked interactions

| Prompt # | Interaction |
|---|---|
| 6 | Question: Animal Farm / assumption-distortion analogy |
| 11 | Note: FIFO / convoy effect |
| 14 | Note: response time |
| 22 | Discussion: response time vs. turnaround in interactive workloads |
| 23 | Character / actor analysis |
| 28 | Interactive quiz (3 questions) |

---

## Scoring instruction given to the models

Evaluate the complete prompt–response interaction on five dimensions (clarity, accuracy, insight, Bloom’s Taxonomy alignment, and engagement) using a 1.0–3.0 scale (1 = low, 2 = moderate, 3 = high). Provide a brief qualitative justification for the ratings.

---

## Notes for readers of the repository

- Paper figures report *means of the four model scores*, not a single model.
- High scores clustered near 2.5–3.0. That may reflect strong replies, a ceiling on the 3-point scale, or both.
- These ratings describe response quality. They are not student learning-outcome scores.
