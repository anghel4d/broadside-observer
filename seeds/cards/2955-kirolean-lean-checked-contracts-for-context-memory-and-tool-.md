---
title: "KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses"
authors:
  - "Yaroslav Kharkov"
  - "Ferhat Erata"
  - "Behrooz Omidvar-Tehrani"
  - "Rajdeep Mukherjee"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.33911"
doi: null
source: "https://arxiv.org/abs/2612.33911"
version_reviewed: "arXiv v1 PDF. Read through: abstract, introduction, verification method, case studies scope, limitations, conclusion"
topics:
  - "agent-harness"
  - "lean"
  - "formal-verification"
  - "concurrency"
  - "tool-permissions"
seed_rank: 2955
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "agents"
relevance_score: 8
---

# KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses

## One-sentence takeaway

Coding agents build executable Lean models of harness components, prove or refute their contracts, then replay counterexamples against the unmodified implementation; on the open-source KiroCrew this produced six reproduced findings and two merged fixes.

## Why it matters here

A concrete, reusable recipe for checking the parts of an agent harness that unit tests miss (stale permit release, cancellation, read-only approval), and a template for how much to trust each piece of evidence.

## Key ideas

- 39 catalog contracts: 25 core queue, classifier and lifecycle contracts and 14 supplemental memory and context targets.
- Model-to-code correspondence is checked by differential testing on generated inputs; agreement on samples is not claimed as refinement.
- Only failures replayed on the unmodified code count as reproduced; repaired-model proofs are not claimed to verify the patches.
- Axiom audits allow only propext, Classical.choice and Quot.sound; humans review theorem statements.

## Caveats

- One harness, no matched testing baseline, no independent measure of specification faithfulness.
- Compute and human review effort are not quantified.
- The artifact is listed as not yet released.

## Links

- Abstract: https://arxiv.org/abs/2612.33911
- PDF: https://arxiv.org/pdf/2612.33911
