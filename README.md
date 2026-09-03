# AI-Assisted Structured Reading

Supplementary materials for:

Elarde, J., Bruster, B., & Hasan, M. (2025/2026). *AI-assisted structured reading for higher-order thinking in computing education.* Manuscript submitted to the National Social Science Technology Journal.

This repository documents a reusable protocol for reading dense technical material with a conversational AI. The case study analyzed in the paper is Chapter 7, “CPU Scheduling,” from *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau & Arpaci-Dusseau, 2018).

**Get the textbook chapter from the authors, not from this repository:**

- Book site: https://pages.cs.wisc.edu/~remzi/OSTEP/
- Chapter 7 PDF: https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf

This repository does **not** host OSTEP PDFs or any other copyrighted textbook or novel.

---

## What this repository contains

| Path | Contents |
|---|---|
| `protocol/initiating-prompt.md` | Standardized teaching-assistant prompt used to start the session |
| `protocol/scoring-rubric.md` | Five-dimension 1.0–3.0 rubric (clarity, accuracy, insight, Bloom alignment, engagement) |
| `logs/ostep-ch7-cpu-scheduling-29-turns.md` | Full 29-turn prompt–response log (reader notes and questions; not the textbook text) |
| `evaluation/llm-jury-instruction.md` | Exact scoring instruction given to the four models |
| `evaluation/scores-29-pairs.csv` | All 29 LLM-jury scores |
| `evaluation/scores-14-pairs.csv` | The 14 pairs reported in the paper figures |
| `evaluation/human-ratings-6-pairs.csv` | Human check on 6 of the 14 pairs |
| `evaluation/figures/` | Figure 1 (foundational / mid-level) and Figure 2 (higher-order / synthesis) |

The original public files on this repository were literary and physics protocol illustrations:

- `examples-archived/AI Assisted Reading Interactions Assessment.pdf`
- `examples-archived/AI Assisted Reading Prompt Engineering Guide V5.pdf`
- `examples-archived/Chapters 1-6 The Great Gatsby V2 Log.pdf`
- `examples-archived/Chapters 7-9 The Great Gatsby V2 Log.pdf`
- `examples-archived/Reading Textbook Mechanical Universe Chapter 2 V4.pdf`

Those files are **not** part of the NSSA analysis. They remain available only as earlier examples of the same reading protocol.

---

## Protocol in brief

1. Start the thread with the standardized initiating prompt.
2. While reading, enter `Note:` items (Feynman-style restatements) and `Question:` items.
3. At chapter checkpoints, request a notes summary, conceptual analysis, optional system-component role-play, a short quiz, and/or a creative synthesis task.
4. Keep the thread as a persistent study log.

The method is grounded in active recall, the Feynman Technique, and Bloom’s Taxonomy. The distinctive technical adaptation is role-play of *system components* (for example, the CPU scheduler) rather than literary characters.

---

## Evaluation snapshot

- Session size: 29 prompt–response pairs
- Reported sample: 14 pairs chosen to cover the protocol’s main functions
- LLM jury (6 July 2026): SuperGrok 4, ChatGPT 5.5 High, Gemini 3.5 Flash, Claude Sonnet Medium
- Scale: 1.0 = low, 2.0 = moderate, 3.0 = high
- Human check: 6 of the 14 reported pairs
- Human mean 2.89 vs. LLM-jury mean 2.84 (mean absolute difference 0.06)

This is an exploratory quality check of AI responses. It is **not** a measure of student learning outcomes.

---

## How to reproduce the reading session

1. Open Chapter 7 from the official OSTEP site linked above.
2. Start a new conversation with a current LLM.
3. Paste the text in `protocol/initiating-prompt.md`.
4. Read the chapter yourself. Enter your own `Note:` and `Question:` items. Do not paste long textbook excerpts.
5. At the end of the chapter, request summary, role-play, quiz, and a design task as described in the paper.

---

## Copyright and source practice

- OSTEP chapters are freely available from the authors. Link to them. Do not copy the chapter into this repository.
- The case-study log contains original reader notes, questions, and AI replies.
- Treat AI explanations as supplementary. Verify technical claims against the original chapter.

---

## Suggested citation

Elarde, J., Bruster, B., & Hasan, M. (2025). *AI-assisted reading project repository* [Unpublished project repository]. https://github.com/jves1/AIReading

Arpaci-Dusseau, R. H., & Arpaci-Dusseau, A. C. (2018). *Operating systems: Three easy pieces.* Arpaci-Dusseau Books. https://pages.cs.wisc.edu/~remzi/OSTEP/

---

## Contact

Joseph Elarde, Ph.D. — Cyber AI Innovations, LLC  
Barry Bruster — Cyber AI Innovations, LLC  
Mir Hasan, Ph.D. — Austin Peay State University
