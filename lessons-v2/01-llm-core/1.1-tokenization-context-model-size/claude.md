# Lesson 1.1 — Tokenization, Context & Model Size

**Series:** 1 · LLM Core · **Format:** concept + 3 interactive labs, ~1 hour · **Status:** built

## Objective
Build working intuition for the three knobs that decide whether an LLM application is feasible,
fast, and good enough: **how text becomes tokens**, **what the context window holds and costs**,
and **how model size trades off against the task and the hardware it must run on**. The audience
is general R&D; Python fluency is assumed but the labs center on *experimentation and
interpretation*, not writing algorithms.

## Prerequisites
- Lesson 1.0 (what an LLM is; next-token prediction).
- Comfort running and editing notebook cells. No ML math.

## Concept outline & labs

### 1.1.1 What is a token?
Text is split into sub-word **tokens** by a learned tokenizer; tokens — not words or characters —
drive cost, latency, and what fits in context. Dense technical text (units, part numbers,
acronyms, code) fragments into more tokens per character than prose, and different model families
tokenize the *same* text differently.
- **Lab:** a `show_tokens()` helper over contrasting example strings; a **scratchpad cell** for the
  student's own text; a **cross-model** comparison (tiktoken vs. the real Llama 3.2 tokenizer).

### 1.1.2 What is a context window?
The window is one shared token budget holding the **system prompt + reference context + chat
history + the model's own "thinking" + the answer**. What the framework manages vs. what the user
controls. Bigger windows cost more and attend unevenly; the output shares the budget with the input.
- **Lab:** a deliberately **small context window** on the small model. The student edits the system
  prompt and the user query against a fixed reference passage; the cell shows per-part token counts,
  the running total, and the **remaining output budget**, then generates so they watch the answer get
  squeezed as the prompt grows.

### 1.1.3 Model selection (small vs. large)
Model size vs. context size vs. fitting on a specific GPU. The smallest model that reliably does the
job wins; bigger buys reasoning at the cost of VRAM and latency.
- **Lab:** two tasks run on **both** the small (Llama 3.2 1B) and large (Gemma 4 12B) models:
  - **A — well-defined / structured:** parse a blurb into a fixed JSON shape (small model suffices).
  - **B — multi-step reasoning:** a throughput/bottleneck problem with no formula to pattern-match;
    the small model takes a wrong shortcut (adds the times), the large model reasons it out correctly.
  - Each run reports wall-clock time (and a VRAM note). Optional: 1B on CPU vs GPU timing.

### 1.1.4 Interview
Up to 3 whiteboard-style questions, administered by the instructor agent (`notebook_agent.md`),
critiquing the student's approach rather than checking recall.

## Models
- Small: `models/llama-3.2-1b-instruct-q4_k_m.gguf`.
- Large: `models/gemma-4-12b-it-qat-q4_0.gguf` (Gemma 4 12B; symlinked; see `models/models.md`).
Resolved by in-repo name via a walk-up search — no machine-specific paths.

## Logbook hook
After the interview, append a Lesson 1.1 entry to `../../Evaluation.md`: per-question notes and
Knowledge + Creativity/problem-solving scores; flag any misconception about tokens, context budgeting,
or "bigger is always better."
