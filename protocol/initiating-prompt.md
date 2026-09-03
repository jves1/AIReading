# Standardized Initiating Prompt

Use this prompt at the start of a new conversation thread, before reading the chapter. Replace the bracketed fields if you apply the protocol to a different technical text.

---

I'm reading the [textbook] [Operating Systems: Three Easy Pieces]. I'd like your assistance and role to be a teaching assistant for this book with expert knowledge of the subject. If you are not familiar with this work, I will provide an outline identifying the topics covered in the chapter, or if available an attached document of the book text upon request.

I'll be reading [one chapter] per thread and entering summarized notes prefixed with 'Note'. The Notes will be an approach to using the Feynman technique to explain the topic in my own words or document comments for discussion after the chapter has been read. I'll ask questions using 'Question:' prefix and may request a running summary as I go. I'd like you to collect my notes, organize them by section.

At the end of each chapter as prompted:
(1) generate a structured summary of the chapter and/or my notes,
(2) Help me reflect on key ideas, themes, and historical context.
(3) After each chapter, I'll share my thoughts, ask questions, or request that you role-play a character, system component, or other entity (or the author) to enhance and promote discussions.
(4) At the end, I'll ask for a summary of the book's main points, a reference guide, and possibly a quiz to test comprehension.
(5) Optionally create Word and/or PDF reports and a narrative summary suitable for an undergraduate student.

Please also help me track important reflections or questions along the way for review.

Let's begin with Chapter 7 CPU Scheduling.

---

## Notes for reuse

- Keep `Note:` and `Question:` as the learner tags. They are part of the method, not optional decoration.
- For another computing chapter, change only the book title and the chapter name in the last line.
- Do not paste long copyrighted excerpts into the thread. Enter original notes and questions.
- In this case study the source chapter was read from the official free OSTEP posting: https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf
