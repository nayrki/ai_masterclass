# Lesson 1.0 — Introduction & Background

**Series:** 1 · LLM Core · **Format:** reading-first, < 1 hour · **Status:** built

## Objective
Give a general R&D reader an accurate, jargon-light mental model of *what an LLM is, what it
does, and where it fails* — enough to make sense of every lesson that follows. This is the
shortest lesson in the series: mostly reading, one optional "see it live" demo. No coding
required.

## Prerequisites
None. Curiosity about how these tools actually work. (Python only needed for the optional demo.)

## Concept outline
1. **What is an LLM and what does it do?** — a model that continues text plausibly; trained on
   large text corpora; the everyday R&D jobs it's good at (draft, summarize, extract, answer,
   transform). Framed as a *tool*, not an oracle.
2. **Next-token prediction** — the single mechanism underneath everything: predict the next
   token, sample it, append, repeat. Why this produces fluency, and why fluency ≠ truth.
3. **Limitations & guardrails** — hallucination, no calibrated confidence, stale/missing facts,
   no arithmetic guarantee. The four guardrail families (verify, retrieve, give it tools,
   human-in-the-loop) as forward-pointers to later lessons.

## Interactive element (optional)
One clearly-optional cell loads the small local model (Llama 3.2 1B) and shows the **top-k
next-token candidates with probabilities** for a short prompt — making "next-token prediction"
concrete. The lesson reads fully without running it (no GPU required to read).

## Logbook hook
None. Lesson 1.0 has no interview; assessment begins in Lesson 1.1.
