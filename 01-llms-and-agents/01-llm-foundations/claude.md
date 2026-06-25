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

## Concept outline
1. **Tokens, not words** — tokenization, why token counts drive cost/latency/context, how the same
   text tokenizes differently across models. (Hands-on: inspect tokenization with `tiktoken`.)
2. **What the model actually is** — next-token prediction, the transformer at arm's length
   (attention as "what to look at"), why this explains both fluency and hallucination.
3. **Context windows & memory** — what fits, what gets lost, position effects, the cost curve of
   long context. Implication for feeding specs/standards.
4. **The capability/limit map** — what LLMs are reliably good at vs. structurally bad at
   (arithmetic, fresh facts, calibrated uncertainty); why this motivates RAG, tools, and evals later.
5. **Open-weight model landscape** — model families and size tiers; how to pick by task vs. hardware;
   licensing/provenance concerns for defense use.
6. **Serving tradeoffs (on-prem → cloud)** — `llama.cpp` (single box, GGUF, quantized, CPU/edge),
   `vLLM` (GPU throughput, batching, OpenAI-compatible API), raw `transformers` (research/flexibility).
   Latency vs. throughput vs. footprint, and the cloud-scaling path when it comes online.

## Offline demo plan
A small, dependency-light script (`token_explorer.py`) that runs **fully offline**: tokenizes
sample engineering text, reports token counts, and prints a comparison table of model/serving
tradeoffs. No model download or network required. Scales later to a live local endpoint (vLLM /
llama.cpp server) when GPU/cloud is available — noted inline.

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
