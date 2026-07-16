# Lesson 3.1 — AI-Augmented Design Rigor

**Section:** Embedding AI into R&D Workflows · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Apply the LLM toolkit (Section 1) to the engineering work the learner leads: making requirements,
specs, and design reviews more *rigorous* — catching inconsistencies, gaps, and traceability breaks
that humans miss under volume and fatigue.

## Prerequisites / refresher
- Section 1, especially structured outputs (1.2), RAG (1.3), and evaluation (1.5).

## Concept outline
1. **Where rigor breaks down** — requirement ambiguity, conflicting specs, lost traceability,
   review fatigue; the high-cost, late-discovery failure modes in R&D.
2. **AI as a rigor amplifier, not author** — assistive checks that surface issues for human
   judgment; why "suggest, don't decide" is the right posture in engineering.
3. **Requirement analysis** — consistency/ambiguity/testability checks; extracting structured
   requirements from prose; conflict detection across documents.
4. **Traceability** — linking requirements ↔ design ↔ tests; using retrieval to find orphans and gaps.
5. **Design-review assistance** — checklists, prior-issue recall, "what's missing" prompting;
   keeping the engineer in the loop and accountable.
6. **Trust calibration** — every finding cites its source; measuring false-positive/negative rates
   so the tool earns adoption rather than alert-fatigue.

## Offline demo plan
Offline demo over sample requirements: structured extraction + a consistency/ambiguity checker that
flags issues *with citations* (using local model or deterministic mock), plus a tiny precision/recall
check on seeded issues. Fully offline; cloud model swap-in noted.

## Interview questions (do not reveal answers)
1. Design an assistant that flags requirement conflicts across a 300-page spec set. How do you keep
   engineers trusting it instead of ignoring its alerts?
2. The tool flags 200 "issues," 180 are noise. What's your remediation strategy, and how do you
   measure success?
3. Where must a human remain the decision-maker, and how do you enforce that in the workflow?
4. (Stretch) How would you prove to a program manager this tool reduced late-stage defects?

**Rubric:** Knowledge = applying RAG/structured-output/eval to rigor tasks. Creativity = adoption,
trust calibration, and human-in-the-loop design. Probe over-automation of engineering judgment.

## Logbook hook
Append Lesson 3.1 entry: did they connect Section-1 tools to real R&D rigor with proper human gating?
