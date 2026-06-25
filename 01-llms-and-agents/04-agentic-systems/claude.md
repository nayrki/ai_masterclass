# Lesson 1.4 — Agentic Systems & Tool Use

**Section:** LLMs & Agentic Systems · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Understand what makes an LLM "agentic" — tool use, planning, and multi-step control loops — and
develop judgment about when agency adds value vs. when it adds risk and cost.

## Prerequisites / refresher
- Lessons 1.2–1.3: structured outputs (the basis of tool calls) and retrieval (a tool).

## Concept outline
1. **From completion to action** — tool/function calling: the model decides, your code executes.
2. **Control loops** — ReAct (reason→act→observe), plan-then-execute, reflection; the agent loop
   as a state machine you own.
3. **Orchestration frameworks** — langchain / langgraph and what they actually buy you vs. plain code;
   when a framework is overkill.
4. **Multi-step & multi-agent** — decomposition, delegation, where coordination overhead bites.
5. **Guardrails & failure modes** — loops that don't terminate, tool misuse, compounding errors,
   prompt injection via tool outputs; bounding cost and blast radius.
6. **On-prem agents** — local tool execution, smaller models as planners, deterministic fallbacks;
   cloud scaling later for heavier reasoning.

## Offline demo plan
A small ReAct-style agent with 2–3 local tools (e.g., a calculator and the Lesson 1.3 retriever)
answering a multi-step engineering question, with explicit step limits and logging. Fully offline;
swappable planner model for cloud later.

## Interview questions (do not reveal answers)
1. Design an agent that helps triage failed test reports by pulling related specs and prior cases.
   What tools, what loop, and where do you put the guardrails?
2. Your agent occasionally enters a reasoning loop and burns the whole token budget. Give three
   independent mechanisms to prevent that.
3. A tool returns attacker/garbage-controlled text. How does that compromise the agent, and how do
   you contain it?
4. (Stretch) When is a single well-prompted call strictly better than an agent for the same task?

**Rubric:** Knowledge = tool-use + control-loop mechanics. Creativity = guardrail design and
sober cost/risk reasoning. Probe enthusiasm for agents without containment thinking.

## Logbook hook
Append Lesson 1.4 entry: did they design for termination, containment, and "do I even need an agent?"
