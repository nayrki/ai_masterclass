# Evaluation Logbook

A running record of completed lessons: what was learned, and an honest, critical assessment of
the learner's performance. This file is **fed forward** into the planning of subsequent lessons —
weaknesses identified here are reinforced later, and confirmed strengths are built upon.

## How to read / maintain this log

Each completed lesson gets an entry using the template below. The instructor fills it in *after*
the evaluation dialogue, scoring two axes:

- **Knowledge** — accuracy and depth of understanding of the concept.
- **Creativity / problem-solving** — quality of reasoning when applying the concept to novel,
  unseen situations.

Scores are on a 1–5 scale (1 = significant gap, 3 = solid working competence, 5 = expert-level,
could teach it). Be fair, honest, and critical. Record specifics, not platitudes.

### Carry-forward summary (most recent first)

> _Rolling list of standing strengths to build on and weaknesses to target in upcoming lessons.
> Update after each lesson. Empty until the first lesson is completed._

- **Strength:** Reframes problems before answering — challenges question premises when warranted (Q1c), distinguishes deployment scenarios before recommending (Q4). Build on this; give him ambiguous prompts and reward the reframing.
- **Strength:** Hardware/serving intuition is grounded in his actual world (Jetson, on-prem vLLM, airgapped constraints). Use concrete defense/manufacturing scenarios over generic ones.
- **Weakness:** Tends to skip the *programmatic/middle* layer of safeguards — jumps from prompt-level guidance straight to human-in-the-loop, missing automated verification layers (string-matching quotes, schema validation, etc.). Revisit in Lesson 1.3 (RAG) and 1.5 (evals).
- **Weakness:** Under-weighted the data-path / classification dimension of cloud migration — thinks in terms of API + infra, not data sovereignty. Worth pressing in later agent/deployment lessons.
- **Gap to confirm:** Eval suites as a first-class deliverable (not as an afterthought) — hasn't surfaced this on his own yet. Lesson 1.5 will test whether it lands.

---

## Entry template

```
### Lesson X.Y — <Title>   (completed YYYY-MM-DD)

**Concept covered:** <one line>

**Knowledge: N/5** — <evidence-based justification>
**Creativity / problem-solving: N/5** — <evidence-based justification>

**Strengths observed:**
- ...

**Gaps / weaknesses observed:**
- ...

**Follow-up to revisit in later lessons:**
- ...

**Notes / standout responses:**
- ...
```

---

## Completed lessons

### Lesson 1.1 — LLM Foundations & the On-Prem Model Landscape   (completed 2026-05-22)

**Concept covered:** Tokens, next-token prediction, context windows, capability/limit map, open-weight landscape, and serving tradeoffs (llama.cpp vs. vLLM vs. transformers) for on-prem → cloud deployment.

**Knowledge: 4/5** — Correctly grounded the model as a predictive system without a fact store; articulated *why* hallucination is structural rather than a bug; understood that "fluency ≠ truth" and that confidence is uncalibrated. Knew the serving stacks well enough to dismiss `transformers` for production and treat llama.cpp/vLLM as situational. One real gap: initially called the serving stack "largely irrelevant" on the one-GPU MIL-STD scenario, missing that the GPU-VRAM-vs-model-size constraint is precisely what forces GGUF quantization (and therefore llama.cpp) into the picture. Recovered well on every other front.

**Creativity / problem-solving: 5/5** — Independently reinvented structure-aware RAG (TOC-driven chunking) before being taught it. Pushed back correctly on Q1c by distinguishing summarization from retrieval — recognized that chasing cross-references past depth-1 stops being a summary, which is a more sophisticated framing than the question itself offered. Q3 examples (Jetson VLM for defect inspection; small CPU model for shorthand-to-JSON parsing) were drawn from his actual work and hit the right axes (footprint, latency, task scope). Q4 cleanly distinguished off-the-shelf vs. custom model migration paths and surfaced the on-prem-vLLM middle ground unprompted.

**Strengths observed:**
- Challenges question premises when they're flawed rather than answering on autopilot (Q1c).
- Strong systems intuition — thinks in terms of constraints (hardware, audit, network) not just capabilities.
- Concrete, scenario-driven reasoning rooted in his manufacturing/defense context.
- Correct instinct that *all* LLM-produced references require verification — no overconfidence in the tech.

**Gaps / weaknesses observed:**
- Skipped the programmatic verification layer between prompt-grounding and human review (Q2a). Tends to think in two layers (model + human) when three or four exist.
- Under-weighted hardware-driven serving choices in Q1a; treated llama.cpp and vLLM as interchangeable when VRAM math actually picks for you.
- Did not surface evaluation suites as the safety mechanism when swapping models behind a stable endpoint (Q4) — likely because evals haven't been formally introduced yet, but worth tracking.
- Q4 framed cloud migration as API + infrastructure; missed data classification / network topology as the typically-larger lift in defense.

**Follow-up to revisit in later lessons:**
- **Lesson 1.2 (Prompting):** push him on *why* prompt-level "don't hallucinate" instructions structurally fail, since he leaned on prompt-grounding as a primary safeguard.
- **Lesson 1.3 (RAG):** he's already pre-invented chunking and quote-grounding — challenge him on the harder failure modes (cross-references, retrieval recall vs. precision, chunk boundaries cutting requirements).
- **Lesson 1.5 (Evaluation):** test whether he can design an eval suite *before* picking a model, and whether he treats the eval as the deliverable that makes endpoint-swapping safe.
- **Section 3 (R&D / deployment):** revisit data-path and classification constraints as a first-class design dimension.

**Notes / standout responses:**
- Q1c reframe: "If you go deeper than a first layer of references, it's probably no longer really a summary; even just the TOC should have realistically been enough for a document summary." — Genuine senior-engineer instinct to interrogate the task before the tool.
- Q4 middle-ground: surfacing on-prem vLLM as a deliberate choice (avoids external-provider qualification, leverages existing infra) showed he's thinking about the defense procurement reality, not just the technical surface.
