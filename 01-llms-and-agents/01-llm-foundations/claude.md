# Lesson 1.1 — LLM Foundations & the On-Prem Model Landscape

**Section:** LLMs & Agentic Systems · **Format:** concept-first, ~1 hour · **Status:** plan (this lesson is fully built)

## Objective
Build an accurate mental model of how modern LLMs work — enough to reason about *capabilities,
limits, and total cost* — and survey the open-weight model + serving landscape relevant to an
airgapped defense environment. The goal is judgment, not implementation: which model class, what
context budget, what serving stack, and where the failure modes live.

## Prerequisites / refresher
- Comfort reading Python; no ML math required.
- Vague memory of "transformers" and "tokens" is enough — we re-ground both.

## Structure — concept narrative + three hands-on labs
The lesson interleaves short concept blocks with **three labs**. Each lab states an **Objective**, hands
the student **template code with `# TODO` sections to complete**, and a **self-check** cell that passes
when their logic is correct. Everything runs **fully offline** (only `tiktoken`; graceful regex fallback) —
no model weights, no network. The labs turn the lesson's *judgment* goal into code the student writes and
defends, rather than a demo they watch print.

**Concept blocks (woven around the labs):**
- *Tokens, not words* — tokenization drives cost/latency/context; dense MIL-spec text tokenizes worse;
  the model sees tokens, not letters. → **Lab 1**
- *What the model actually is* — next-token prediction, transformer/attention at arm's length, why this
  explains fluency + hallucination + poor calibration; the capability/limit map. (narrative)
- *Context windows & memory* — shared prompt+output budget, what gets lost ("lost in the middle"), why
  you can't paste the corpus → the seed of RAG. → **Lab 2**
- *Open-weight landscape + serving tradeoffs* — size tiers; `llama.cpp` (edge/GGUF/quantized) vs `vLLM`
  (GPU throughput/batching/OpenAI-compatible API) vs raw `transformers` (research); latency vs throughput
  vs footprint; provenance/licensing as a defense qualification gate; the cloud-ready stable-endpoint
  posture. → **Lab 3**

**Labs:**
1. **The token economy** — *Objective:* answer "does this fit, and what does it cost?" Student completes
   `report(text)` (chars/token) and `monthly_cost(...)`; stretch shows why the model can't count letters.
2. **Context budgeting** — *Objective:* "why can't I just paste the whole spec?" Student completes
   `pages_that_fit(...)` and a greedy `pack_context(chunks, budget)` — the skeleton of retrieval.
3. **The model & serving decision tool** — *Objective:* "which model, which server, what breaks?" Student
   completes `recommend(scenario)` → size tier + serving stack + **named top failure mode**, tested against
   four scenarios (incl. the airgapped 400-page summarizer and the edge/cloud split).

The instructor agent (`notebook_agent.md`) QAs the student's lab code with hints (never solutions), then on
request runs the interview — critiquing the *approach*, not parroting it.


## Interview questions (instructor administers; do not reveal answers)
1. You must summarize 400-page MIL-STD documents on an airgapped workstation with one GPU. Walk
   me through how token limits and serving choice shape your design. Where does it break?
2. A colleague says "the model is lying to us" about a citation. Reframe that in terms of how LLMs
   actually generate text — and what that implies for where you'd add safeguards.
3. Given a fixed hardware budget, when would you *deliberately* pick a smaller model over a larger
   one? Give a concrete R&D scenario.
4. (Stretch) Your team wants the same assistant on a factory-floor edge box *and* in a future cloud
   tenant. What stays constant and what must change across those two deployments?

**Rubric:** Knowledge = correct grasp of tokens/context/serving tradeoffs. Creativity = quality of
reasoning on the novel scenarios, especially identifying failure modes and constraints unprompted.
Probe any answer that asserts capability without naming a limit.

## Logbook hook
Append a Lesson 1.1 entry to `../../Evaluation.md`: scores, whether they correctly connected
tokenization/context to cost and serving, and any misconception about how LLMs "know" things.
