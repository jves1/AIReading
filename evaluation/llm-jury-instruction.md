# LLM-Jury Scoring Instruction

This is the prompt used to collect the four model ratings of the Chapter 7 CPU Scheduling session.

**Models and date.** SuperGrok 4, ChatGPT 5.5 High, Gemini 3.5 Flash, and Claude Sonnet Medium. Evaluations were conducted on 6 July 2026.

**Attachment given to each model.** The 29-turn log now stored as `logs/ostep-ch7-cpu-scheduling-29-turns.md`.

---

## Verbatim instruction

The attached document lists the prompt/response interaction from the AI-assisted reading of "Operating Systems: Three Easy Pieces," textbook Chapter 7 CPU Scheduling. Please assess the attached AI prompt/responses for the following attributes: clarity, accuracy, insight, bloom taxonomy alignment and Engagement assigning a value of 1.0–3.0 (low to high) for each prompt/response. List in table format (see output example) your scores for each prompt/response interaction identified with the prompt id. Each prompt begins with (nn) You said (nn) represents the prompt id.

---

## How the models used it

- Each model scored all 29 interactions on the five dimensions.
- Numeric results are in `evaluation/scores-29-pairs.csv`.
- The four-model means used in the paper figures are in `evaluation/scores-14-pairs.csv`.
- A separate six-pair packet, using the same scale, was given to a human rater. Those scores are in `evaluation/human-ratings-6-pairs.csv`.

The human packet is not this file. This file is only the instruction sent to the four models.

---

## Source chapter for accuracy judgments

https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf
