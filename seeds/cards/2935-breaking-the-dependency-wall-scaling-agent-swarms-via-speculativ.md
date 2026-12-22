---
title: "Breaking the Dependency Wall: Scaling Agent Swarms via Speculative Execution"
authors:
  - "Yuzhen Mao"
  - "Jerry Gu"
  - "Justin Oh"
  - "Kyle Tianshi"
  - "Genghan Zhang"
  - "Qizheng Zhang"
  - "Azalia Mirhoseini"
  - "Christos Kozyrakis"
year: 2026
venue: "arXiv:2612.30721, December 2026"
arxiv: "2612.30721"
doi: null
source: "https://arxiv.org/abs/2612.30721"
version_reviewed: "arXiv abstract and selected passages of the HTML full text"
topics:
  - "multi-agent"
  - "speculative-execution"
  - "agent-swarms"
  - "scheduling"
seed_rank: 2935
seed_batch: "frontier-2026-12-22"
reviewed: "2026-12-22"
pool: "agents"
relevance_score: 8
cites: []
see: []
---

# Breaking the Dependency Wall: Scaling Agent Swarms via Speculative Execution

## One-sentence takeaway

SpecLM lets idle agents start dependent subtasks on peers' unfinished drafts and merges later draft diffs in without rollback; with four Claude Code (Opus 5.5) agents the authors report 2.34x / 1.75x / 2.50x speedups over one agent on Terminal-Bench Science, DeepSWE and Lean proofs.

## Why it matters here

Broadside runs parallel agents whose speedup is limited by task dependencies. Publishing usable drafts plus per-file version tracking is a concrete harness design to try.

## Key ideas

- The 'dependency wall': once independent work runs out, extra agents idle waiting for upstream outputs.
- Producers publish intermediate drafts; a consumer scores (0-1) whether speculating will shorten the critical path and starts only above a threshold (default 0.5).
- Rollback-free revision tracks file versions per agent and sends targeted diffs only to consumers holding the draft.
- Reported 29% / 10% / 16% faster than the DeLM baseline; 1.62x at four agents with Codex on GPT-6-Astra.

## Caveats

Speculating on unstable drafts adds token cost and revision overhead; a lower gate threshold trades more tokens for lower latency. Numbers are the authors' own, at four agents, on three benchmarks.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.30721
- PDF: https://arxiv.org/pdf/2612.30721
