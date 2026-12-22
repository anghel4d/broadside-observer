---
title: "Refuto: Testing Formalized Mathematics by Interpretation"
authors:
  - "Yifeng He"
  - "Xiaoyun Gong"
  - "Yinzhe Zhao"
  - "Jicheng Wang"
  - "Wenbo Chen"
  - "Hao Chen"
year: 2026
venue: "arXiv:2612.29792, December 2026"
arxiv: "2612.29792"
doi: null
source: "https://arxiv.org/abs/2612.29792"
version_reviewed: "arXiv abstract and selected passages of the HTML full text"
topics:
  - "formal-verification"
  - "lean"
  - "specification-testing"
  - "agents"
seed_rank: 2938
seed_batch: "frontier-2026-12-22"
reviewed: "2026-12-22"
pool: "languages"
relevance_score: 9
cites: []
see: []
---

# Refuto: Testing Formalized Mathematics by Interpretation

## One-sentence takeaway

A checked proof can still prove the wrong statement; Refuto tests definitions by reinterpreting symbols inside Lean, and found 21 defects across five public repositories.

## Why it matters here

Any verification of ano semantics or agent-written proofs depends on the statement meaning what was intended. In the authors' example, breaking a graph-degeneracy definition left all 812 theorems in the module still checking.

## Key ideas

- A protection proof shows every model of the retained theorems satisfies a reference definition; a Padoa separation exhibits an admissible replacement that violates it.
- An isolated LLM agent searches for proofs; a fresh kernel replays each one over three standard axioms.
- Without references it detects 74 of 144 real misformalizations and refutes all 60 false ProofNet statements.
- With body-blind manuscript references it catches 37 of 51 instance-falsifying edits with zero false alarms.

## Caveats

About half of real misformalizations are missed without references, and human reviewers still judge reference fidelity and external facts.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.29792
- PDF: https://arxiv.org/pdf/2612.29792
