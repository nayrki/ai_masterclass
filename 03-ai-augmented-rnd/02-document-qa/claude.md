# Lesson 3.2 — Document & Knowledge QA

**Section:** Embedding AI into R&D Workflows · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Build AI assistants that verify work *against* authoritative documents — standards (e.g., MIL specs),
procedures, and test reports — and understand the verification discipline that makes such a tool
safe to rely on in a compliance-heavy environment.

## Prerequisites / refresher
- Lesson 1.3 (RAG/grounding) and 3.1 (rigor, human gating).

## Concept outline
1. **Compliance QA framing** — "does this artifact conform to that standard?"; the cost of a missed
   nonconformance vs. a false flag.
2. **Grounded verification** — every conformance judgment must cite the governing clause; no
   ungrounded assertions.
3. **Standards as structured knowledge** — parsing clauses/requirements from standards; handling
   cross-references, tables, and revisions.
4. **Test-report validation** — checking results against acceptance criteria; flagging gaps and
   out-of-spec values; unit/tolerance pitfalls.
5. **Verification of the verifier** — measuring the assistant's recall on known nonconformances;
   why a confident-but-wrong compliance tool is dangerous.
6. **On-prem framing** — fully local over sensitive standards; cloud scaling for larger corpora later.

## Offline demo plan
Offline demo: a small standards-conformance checker over sample clauses + a sample test report,
producing clause-cited conformance findings and a recall check on seeded nonconformances. Local
model or deterministic mock; fully offline.

## Interview questions (do not reveal answers)
1. Build a tool that checks test reports against a standard's acceptance criteria. What must it
   *never* do silently, and how do you guarantee that?
2. The standard has a new revision. How do you keep the assistant correct, and how do you detect
   when it's reasoning against the wrong version?
3. How do you validate recall on missed nonconformances when those are exactly the rare, expensive cases?
4. (Stretch) An auditor asks "how do you know this AI didn't miss anything?" Give your honest answer
   and the system design that backs it.

**Rubric:** Knowledge = grounded verification + standards handling. Creativity = validating the
verifier and handling revisions. Probe any tolerance for ungrounded compliance claims.

## Logbook hook
Append Lesson 3.2 entry: rigor around citation, recall on rare cases, and version correctness.
