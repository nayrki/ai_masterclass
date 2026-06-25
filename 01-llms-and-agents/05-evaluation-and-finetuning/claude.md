# Lesson 1.5 — Evaluation, Reliability & the Fine-Tune Decision

**Section:** LLMs & Agentic Systems · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Make the high-leverage architectural decision — **prompt vs. RAG vs. fine-tune** — defensibly, and
build the evaluation discipline that lets you trust an LLM system in high-stakes work.

## Prerequisites / refresher
- The whole section: prompting (1.2), RAG (1.3), agents (1.4). This lesson ties them together.

## Concept outline
1. **Evaluation as the foundation** — you cannot improve or trust what you don't measure;
   offline eval sets, LLM-as-judge (and its pitfalls), task-specific metrics.
2. **Reliability engineering** — hallucination detection, calibration, abstention, human-in-the-loop
   gates for high-stakes outputs.
3. **The decision framework** — prompt (cheapest, fastest) → RAG (private/fresh knowledge) →
   fine-tune (behavior/format/style the others can't reach). A decision tree, not a fashion choice.
4. **Fine-tuning on open weights** — full vs. LoRA/adapters, data requirements, what fine-tuning
   does and *doesn't* fix (it rarely adds facts — that's RAG's job).
5. **Total cost & lifecycle** — drift, re-evaluation, the maintenance burden of each option.
6. **On-prem reality** — LoRA on local GPUs; eval harnesses that run airgapped; cloud scaling later.

## Offline demo plan
A small offline evaluation harness scoring a task across two approaches (e.g., prompt-only vs.
RAG), printing a comparison, plus a decision-tree worksheet. No training run required; LoRA shown
conceptually with a runnable-when-GPU-available stub. Fully offline.

## Interview questions (do not reveal answers)
1. Leadership wants the assistant to "know our internal standards." Engineer A says fine-tune,
   Engineer B says RAG. Adjudicate — what evidence decides it?
2. Design an eval that would actually catch a dangerous regression before it ships to engineers.
3. You fine-tuned and accuracy went *down* on real questions. Give plausible causes.
4. (Stretch) Sketch the smallest reliable system that lets a human safely accept/reject AI-suggested
   design-review findings.

**Rubric:** Knowledge = correct prompt/RAG/fine-tune boundaries + eval methodology. Creativity =
designing evaluations and human-gating for novel high-stakes cases. This lesson also reviews the
whole section — note retained vs. shaky concepts.

## Logbook hook
Append Lesson 1.5 entry + a **section-1 synthesis** note in the carry-forward summary (overall
LLM-pillar strengths/gaps) to steer Section 2 framing.
