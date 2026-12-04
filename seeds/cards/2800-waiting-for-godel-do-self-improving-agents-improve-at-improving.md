---
title: "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"
authors:
  - "Anja Surina"
  - "Thomas Foster"
  - "Louis Kirsch"
  - "Edward Hughes"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2612.06167"
doi: null
source: "https://arxiv.org/abs/2612.06167"
version_reviewed: "v1 (3 Dec 2026), arXiv HTML read (introduction, method, setup, results 4.2-4.4, discussion)"
topics:
  - "autoresearch-experiment-selection"
  - "recursive-self-improvement"
  - "model-vs-harness"
  - "harness-evolution"
  - "evaluation-methodology"
seed_rank: 2800
seed_batch: "frontier-2026-12-04"
reviewed: "2026-12-04"
pool: "agents"
relevance_score: 9
cites:
  - title: "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"
    url: "https://arxiv.org/abs/2612.06167"
    year: 2026
    arxiv: "2612.06167"
    doi: null
  - title: "Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents"
    url: "https://arxiv.org/abs/2505.22954"
    year: 2025
    arxiv: "2505.22954"
    doi: null
  - title: "Hyperagents (public repository used for the re-run ablation)"
    url: "https://github.com/facebookresearch/HyperAgents"
    year: 2026
    arxiv: null
    doi: null
  - title: "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
    url: "https://arxiv.org/abs/2601.11868"
    year: 2026
    arxiv: "2601.11868"
    doi: null
see:
  - "2567-the-rsi-tax-when-recursive-self-improvement-is-not-worth-the-cost"
  - "2242-the-winner-s-curse-in-llm-self-improvement-loops-selection-noise-lock"
  - "1079-helix-model-harness-co-evolution-for-recursive-self-improvement"
  - "2781-measure-then-revise-budgeted-compute-routers-from-a-harness-self-improve"
---

# Waiting for Gödel: Do Self-Improving Agents Improve at Improving?

## One-sentence takeaway

Separating the editor (the agent making a self-modification) from the target (the agent being modified) and comparing initial versus evolved editors on the same targets shows that harness self-modification raises task reward for all five models on three benchmarks, but evolved editors are not reliably better improvers, only cheaper ones (fewer tokens per edit), and a one-sentence prompt fix pointing the fixed editor at its evaluation logs largely closes the "editor evolution" gap reported for Hyperagents.

## Why it matters here

Broadside's rehearsal/practice-loop and autoresearch threads keep running into the same measurement trap: a rising curve looks like compounding self-improvement when it may only be a better target or an easier slice. This paper gives a concrete protocol (editor advantage under matched budgets on fixed targets) that the library's other RSI cards lack, and its result fits the skeptical cluster already carded: selection noise (2242), RSI cost (2567), harness/model co-evolution (1079), and measured-cost revision (2781). Its Hyperagents re-run is also a model-vs-harness lesson: much of the "evolved" gain was information access the base editor simply had not been told about. These bridges are this card's reading.

## Key ideas

- **Measurement problem.** Each self-edit changes both the next editor and the next target, so successive gains mix "better improver" with "more or less headroom". Accelerating benchmark curves are neither necessary nor sufficient evidence of recursive self-improvement.
- **Editor advantage.** The difference in post-edit reward two editors achieve on the same fixed targets, with editors and targets both drawn from one self-referential lineage (no external factors introduced). Agent generation explicitly selects for both task reward and editor advantage.
- **Setup.** Polyglot, Terminal-Bench 2.0 and the ARC-AGI-3 community corpus, with train/validation splits (editors see full train trajectories but only mean validation reward). Five editor models: Kimi-K3, Kimi-K3.1-Pro, GLM-5.3-Flash (each as both meta and task agent), and Claude Sonnet 5.5 and Opus 5.5 as meta agents with GLM-5.3-Flash as the fixed task agent. Model weights are fixed; only harnesses evolve.
- **Results.** All models improve held-out reward; stronger models start and end higher and make larger gains on a fixed task model. In the multi-target editor swap, estimated editor advantages are mostly positive but small and not uniformly distinguishable from zero; both editors help weak targets and can degrade strong ones. Evolved editors mostly generate fewer tokens per edit.
- **What evolved.** Sensible workflow machinery: log analysers, editing guidelines, lineage reconstruction, regression detection, patch validation, separate reviewers, context management, which streamlines work the initial editor could already do rather than improving which intervention it picks.
- **Hyperagents re-run.** With the original prompt the paper reproduces the large gap between full Hyperagents and its fixed-editor ablation; adding one sentence giving the path to previous agents and their evaluation results substantially narrows the median gap.

## Caveats

Harness-only self-modification with frozen weights; the authors note weight-level self-modification may behave differently and that the starting harness shapes the room for improvement. A positive editor advantage would be evidence for a prerequisite of sustained RSI, not proof that the feedback persists. Small, noisy differences with standard-error bars over three edit attempts per target; benchmark-specific generation limits (20 generations for Polyglot and ARC-AGI-3, 10 for Terminal-Bench). The Hyperagents comparison covers paper review and robotics reward design only. Model names are as reported in the paper.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.06167
- PDF: https://arxiv.org/pdf/2612.06167
- Hyperagents repository used in the re-run: https://github.com/facebookresearch/HyperAgents
