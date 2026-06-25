# Lesson 1.2 — Prompt Engineering & Structured Outputs

**Section:** LLMs & Agentic Systems · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Treat prompting as engineering, not incantation: build prompts that produce *reliable, structured,
checkable* outputs from engineering documents — and know how to measure whether a prompt is good.

## Prerequisites / refresher
- Lesson 1.1 (tokens, capabilities/limits). Recall why models hallucinate and why output format matters.

## Concept outline
1. **Anatomy of a robust prompt** — role/instruction/context/format separation; why structure beats cleverness.
2. **Structured outputs** — JSON/schema-constrained generation, grammars/constrained decoding,
   why machine-parseable output is the bridge from "chat toy" to "system component."
3. **Reasoning controls** — when step-by-step helps vs. hurts; few-shot vs zero-shot; eliciting
   calibrated "I don't know."
4. **Extraction & transformation patterns** — pulling fields from specs, test reports, requirements;
   handling tables and units.
5. **Prompt evaluation** — building a tiny labeled set and scoring prompts objectively;
   regression-testing prompts as they change. (Bridges to Lesson 1.5.)
6. **On-prem reality** — smaller open-weight models need tighter prompts; what to lean on when you
   can't rely on a frontier model.

## Offline demo plan
Schema-constrained extraction over a sample spec snippet using a local model endpoint (or a mocked
deterministic responder if no model is present), plus a minimal prompt-eval harness scoring outputs
against expected fields. Runs offline; scales to a stronger cloud model unchanged.

## Interview questions (do not reveal answers)
1. You need 50 fields extracted from inconsistent supplier datasheets with zero tolerance for
   silent errors. Design the prompt + validation strategy. How do you catch the failures you can't see?
2. A prompt works on the frontier model but fails on the on-prem 8B model. Diagnose the likely
   causes and your remedies.
3. When would chain-of-thought *reduce* reliability for a structured-extraction task?
4. (Stretch) How would you prove to a skeptical quality engineer that prompt v2 is actually better than v1?

**Rubric:** Knowledge = structured-output + eval concepts. Creativity = validation design and
failure-detection thinking. Probe answers that trust raw model output without verification.

## Logbook hook
Append Lesson 1.2 entry: did they instinctively design for verification and measurement?
