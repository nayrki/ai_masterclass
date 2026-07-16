# AI Masterclasses

A personal, instructor-led course to deepen applied AI expertise for R&D leadership in a
defense/manufacturing context. Built per the charter in [`Claude.md`](./Claude.md).

## How it works

- **15 lessons across 3 sections**, one single-focus deep dive per lesson (~1 hour each).
- **Concept-first**: strategy, architecture, and decision-making lead; code is light and illustrative.
- **Offline-first, cloud-ready**: examples assume on-prem / open-weight tooling that can later scale
  to cloud resources. The shared Python environment lives in the root `.venv`.
- **Active teaching**: each lesson ends with interviewer-style questions ("apply concept X to a novel
  situation Y"). The instructor evaluates knowledge *and* creativity, probes gaps, and does **not**
  hand over answers.
- **Logbook**: on completing a lesson, a summary + evaluation is appended to [`Evaluation.md`](./Evaluation.md),
  which is fed forward into planning later lessons.

## Sections

| # | Section | Folder |
|---|---------|--------|
| 1 | LLMs & Agentic Systems | `01-llms-and-agents/` |
| 2 | Computer Vision / Inspection | `02-computer-vision-inspection/` |
| 3 | Embedding AI into R&D Workflows | `03-ai-augmented-rnd/` |

Each lesson folder holds a `claude.md` plan. Lessons are built **incrementally** — the full,
runnable lesson content is generated when you start that lesson, not all in advance.

## Running a lesson

```bash
source .venv/bin/activate      # shared environment
pip install -r requirements.txt  # deps grow as lessons are built
```

Open the lesson folder and follow its `claude.md` (or built lesson notebook/readme). Tell the
instructor (Claude) "I'm starting lesson X.Y" to have it build/run that lesson and conduct the
evaluation.

## Curriculum at a glance

**1 — LLMs & Agentic Systems**
1. LLM Foundations & the On-Prem Model Landscape
2. Prompt Engineering & Structured Outputs
3. RAG over Technical Corpora
4. Agentic Systems & Tool Use
5. Evaluation, Reliability & the Fine-Tune Decision

**2 — Computer Vision / Inspection**
1. CV Foundations: Classical vs Deep Learning
2. Defect Detection & Classification
3. Object Detection & Segmentation
4. Anomaly Detection & Unsupervised Inspection
5. Deployment & Edge Inference for Vision

**3 — Embedding AI into R&D Workflows**
1. AI-Augmented Design Rigor
2. Document & Knowledge QA
3. AI for Planning & Decision Support
4. Multimodal & Data Fusion in R&D
5. Governance, Trust & Integration
