# Lesson 3.4 — Multimodal & Data Fusion in R&D

**Section:** Embedding AI into R&D Workflows · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Combine the course's two technical pillars: reason across **text + images/drawings + sensor/test
data** together. Understand multimodal models and data-fusion patterns, and where fusion genuinely
adds value vs. adds fragility.

## Prerequisites / refresher
- Section 1 (LLMs/RAG/agents) and Section 2 (vision). This lesson fuses them.

## Concept outline
1. **Why fusion** — engineering decisions rarely live in one modality; a defect image + its spec +
   its sensor trace together tell the real story.
2. **Multimodal models** — vision-language models at arm's length; what they can/can't read
   (drawings, charts, schematics) and their failure modes.
3. **Fusion patterns** — early vs late fusion; agent-orchestrated fusion (each modality handled by a
   specialist tool, an LLM reasons over the combined evidence — ties to Lesson 1.4).
4. **Cross-modal grounding** — linking a sensor anomaly to a spec clause to a visual defect;
   citations across modalities.
5. **Compounding uncertainty** — errors multiply across modalities; how to keep the fused system
   honest and bounded.
6. **On-prem framing** — local VLMs + local tools; cloud for heavier multimodal models later.

## Offline demo plan
Offline demo: an agent-orchestrated mini fusion over sample multimodal inputs (a text spec snippet,
a synthetic image result from Section 2, and a sensor reading) producing a single grounded
assessment that cites each modality. Local/mock models; fully offline.

## Interview questions (do not reveal answers)
1. A part fails: you have a defect image, the governing spec, and a sensor trace. Design a system
   that reasons over all three and explains its conclusion with cross-modal citations.
2. Where does multimodal fusion *increase* risk compared to handling each modality separately?
3. A VLM misreads an engineering drawing. How do you detect and contain that?
4. (Stretch) When is "fusion" just expensive theater, and a single modality would do?

**Rubric:** Knowledge = multimodal/fusion patterns. Creativity = orchestration design and sober
uncertainty/risk reasoning. Probe enthusiasm for fusion without containment or a clear value case.

## Logbook hook
Append Lesson 3.4 entry: did they integrate both pillars and reason about compounding uncertainty?
