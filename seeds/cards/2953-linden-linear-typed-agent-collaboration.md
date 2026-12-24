---
title: "Linden: Linear-Typed Agent Collaboration"
authors:
  - "Peixuan Liu"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.32083"
doi: null
source: "https://arxiv.org/abs/2612.32083"
version_reviewed: "arXiv v1 PDF. Abstract, introduction, related work, evaluation excerpts, appendix result tables, conclusion"
topics:
  - "linear-types"
  - "multi-agent"
  - "capabilities"
  - "agent-harness"
  - "programming-languages"
seed_rank: 2953
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "languages"
relevance_score: 9
---

# Linden: Linear-Typed Agent Collaboration

## One-sentence takeaway

Linden makes write authority over files, tools and other resources a linear value that cannot be duplicated and must be consumed exactly once, so agents collaborating on shared state transfer ownership explicitly instead of sharing a sandbox.

## Why it matters here

This puts a type-system answer to the multi-agent coordination problem: unique ownership, read-only projections and a participant tree. It connects agent harness design to the ownership and capability ideas relevant to ano and to any setup where several agents edit one tree. The ano bridge is mine.

## Key ideas

- Each resource and its update authority is one linear value; transfers follow direct parent-child edges.
- Humans, agents and terminals sit in one participant tree that constrains lifecycle control and resource transfer while leaving messaging flexible.
- A core calculus with proofs (sketched in appendices) of type safety, unique ownership, role authenticity, capability confinement and atomic observation, plus an executable language and runtime authority manager.
- Reported: 117/117 enforcement tests with about 4 ms added latency on versioned writes; +8.1 points on Terminal-Bench 2.1 with delegation versus a sandbox; 89.7% with Linden-Team on CooperBench Flash.

## Caveats

- Single-author preprint with proof sketches, not a mechanized proof.
- Silo-Bench comparisons use the common completed subset; many trials were censored.
- The author states AI tools assisted software development and drafting.

## Links

- Abstract: https://arxiv.org/abs/2612.32083
- PDF: https://arxiv.org/pdf/2612.32083
