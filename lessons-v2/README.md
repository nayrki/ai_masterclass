# Lessons V2

A re-organized rebuild of the masterclass content for a **general R&D audience**
(research, engineering, manufacturing) — not the defense-specific framing of the original
`01-llms-and-agents/` series. Python fluency is assumed, but **writing Python is not the
focus**: labs ship working code with interactive knobs, and ask you to *observe, interpret,
and reason* rather than implement algorithms.

## Structure

```
lessons-v2/
  01-llm-core/
    1.0-introduction/                      # reading-first background (< 1 hour)
    1.1-tokenization-context-model-size/   # 3 interactive labs + interview
  Evaluation.md                            # V2 logbook (separate from the V1 root one)
```

## How the lessons run

- **Offline-first.** All weights are local GGUF files under `<repo>/models/`, served with
  `llama-cpp-python`. No network access is needed to take a lesson.
- **Two local models** (see `../models/models.md`):
  - **Small** — Llama 3.2 1B Instruct (Q4_K_M, ~770 MB). Fast; runs on CPU or GPU.
  - **Large** — Gemma 4 12B Instruct (QAT Q4_0, ~7 GB). Stronger reasoning; needs a GPU.
- **Shared environment.** Use the root `.venv` and `requirements.txt`. Each lesson folder
  has a `claude.md` (plan), a `lesson.ipynb`, and a `notebook_agent.md` (the instructor /
  interviewer system prompt for Claude).

## Teaching model

Each lesson is concept-first and ends with the instructor switching into **interviewer**
mode: whiteboard-style questions where Claude critiques your *approach* — probing gaps and
pushing counter-scenarios — and records an honest evaluation in `Evaluation.md`.
