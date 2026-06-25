# Lesson 1.3 — RAG over Technical Corpora

**Section:** LLMs & Agentic Systems · **Format:** concept-first, ~1 hour · **Status:** built

## Objective
Understand retrieval-augmented generation as the primary way to ground an LLM in your *own*
technical knowledge (specs, standards, internal reports) without fine-tuning — and learn where RAG
quality is actually won or lost.

## Prerequisites / refresher
- Lesson 1.1 (context limits → why we retrieve instead of stuffing everything in).
- Lesson 1.2 (grounded, citable structured output).

## Concept outline
1. **Why RAG** — fresh/private knowledge, citations, smaller models punch above their weight.
2. **The pipeline** — ingest → chunk → embed → index → retrieve → ground → generate.
3. **Chunking is the hard part** — semantic vs fixed chunks, tables/figures, why bad chunking
   silently wrecks answers on technical docs.
4. **Embeddings & vector search** — open-weight embedding models, similarity, local vector stores;
   cosine vs. reranking.
5. **Grounding & citations** — forcing answers to cite retrieved spans; detecting unsupported claims.
6. **Failure modes & evaluation** — retrieval miss vs. generation miss; measuring each. Hybrid
   (keyword + vector) retrieval for jargon/part-numbers.
7. **On-prem first** — fully local embedding + vector DB; cloud scaling path for larger corpora.

## Offline demo plan
A minimal local RAG over a handful of sample spec/standard documents: local embeddings + an
in-memory/lightweight vector store + grounded answers with citations, plus a tiny retrieval-quality
check. Fully offline; swappable to a cloud embedding/model backend later.

## Interview questions (do not reveal answers)
1. Your RAG over MIL-STD docs confidently cites the wrong clause. Walk me through how you'd
   localize whether it's a retrieval or a generation failure — and fix each.
2. Part numbers and acronyms tank your vector search. What do you change and why?
3. How would you evaluate this system before letting an engineer rely on it for a design decision?
4. (Stretch) When is RAG the *wrong* tool, and what would you reach for instead?

**Rubric:** Knowledge = pipeline + failure-mode separation. Creativity = evaluation and retrieval
design for messy technical text. Probe vague "just embed everything" answers.

## Logbook hook
Append Lesson 1.3 entry: grasp of chunking/eval as the real levers; honesty about RAG's limits.
