---
title: "Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent"
authors:
  - "Anantharaman Janakiraman"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.40356"
doi: null
source: "https://arxiv.org/abs/2612.40356"
version_reviewed: "arXiv v1 HTML. Abstract, introduction, limitations"
topics:
  - "agent-harness"
  - "deterministic-code"
  - "tool-use"
  - "agent-evaluation"
  - "llm-as-a-judge"
seed_rank: 2978
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "agents"
relevance_score: 8
---

# Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent

## One-sentence takeaway

A production conversational travel agent was rebuilt around one rule: the language model works out what the traveler means and writes the reply, while code decides everything that must be right (currency, totals, filters applied, map positions, what is saved) from typed data and never by matching the traveler's words.

## Why it matters here

The same split fits command interfaces such as GRID COMMAND's natural-language orders: let the model interpret intent, and let deterministic code own the facts and state changes. The paper also documents concrete incidents where the model filled tool arguments wrongly, and it is candid about evaluation mistakes.

## Key ideas

- For three weeks, travelers asking for flights to London or Rome were told flight search was unavailable because the model passed a city code where the supplier expects an airport code.
- In one week, more than a quarter of car searches came back priced in pounds or euros because the model filled in an optional currency argument.
- Of 308 merged fixes to the agent's behaviour, 80% changed only code and 2% only instruction text; the code-only share was 91% in the latest month.
- Evaluation has four layers: 6,123 offline tests, 136 gated golden cases, simulated travelers with personas played against the deployed system, and scoring of real conversations.
- In eight days simulated travelers held 696 conversations; a judge model raised 223 findings, of which review confirmed 121 as real defects and 65 are fixed.
- Reported measurement failures include a judge that saw less than the agent did, scores collapsed by stale dates, and a new tool that changed turns it had nothing to do with.

## Caveats

- One system, reported by its author, from an internal pilot with a small population of travelers; there is no controlled comparison with a prompt-first design.
- The golden suite has four complete runs, the latest fails a gate, and none covers the current cases.
- The rule has costs: a fixed currency cannot be changed by request, decisions that may not read the traveler's words cost a model call or go unmade, and code that corrects the model must tell the model what it did.

## Links

- Abstract: https://arxiv.org/abs/2612.40356
- HTML: https://arxiv.org/html/2612.40356
- PDF: https://arxiv.org/pdf/2612.40356
