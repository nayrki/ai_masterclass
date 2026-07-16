# Lesson 3.3 — AI for Planning & Decision Support

**Section:** Embedding AI into R&D Workflows · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Use AI to strengthen planning and technical decision-making — risk identification, schedule/resource
reasoning, and structured trade studies — while respecting where LLMs are unreliable (arithmetic,
optimization, calibrated probability).

## Prerequisites / refresher
- Lesson 1.4 (agents/tools — offload math/optimization to tools) and 1.5 (reliability/abstention).

## Concept outline
1. **What AI is good/bad at in planning** — strong at enumeration, surfacing risks, structuring;
   weak at exact scheduling math and calibrated likelihoods → use tools for those.
2. **Risk identification** — eliciting failure modes, pre-mortems, recalling prior-program issues
   via retrieval; breadth as the value-add.
3. **Structured decision frameworks** — trade studies, weighted decision matrices, assumption
   surfacing; AI proposes structure, human supplies judgment and weights.
4. **Schedule/resource reasoning** — decomposition and dependency reasoning with deterministic
   tools doing the arithmetic; LLM as the explainer, not the calculator.
5. **Decision hygiene** — separating assumptions from facts, recording rationale, avoiding
   anchoring on the model's first suggestion.
6. **On-prem framing** — local models + local tools; cloud for heavier reasoning later.

## Offline demo plan
Offline demo: a structured trade-study / weighted-decision-matrix assistant where the LLM (or mock)
proposes criteria and risks while a deterministic tool computes the scoring — illustrating the
"LLM structures, tool calculates" division. Fully offline.

## Interview questions (do not reveal answers)
1. You want AI help planning a new development program. Where do you *trust* it, where do you
   *not*, and how do you wire the untrusted parts to deterministic tools?
2. The model confidently assigns probabilities to risks. Why is that dangerous and what do you do instead?
3. How do you stop a team from anchoring on the AI's first plan?
4. (Stretch) Design a pre-mortem assistant that genuinely broadens risk coverage rather than
   producing generic boilerplate.

**Rubric:** Knowledge = LLM planning strengths/limits + tool offloading. Creativity = decision-hygiene
and anti-anchoring design. Probe over-trust in AI-generated probabilities or schedules.

## Logbook hook
Append Lesson 3.3 entry: did they correctly fence off arithmetic/probability and design for decision hygiene?
