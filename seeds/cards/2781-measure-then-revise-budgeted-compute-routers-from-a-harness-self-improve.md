---
title: "Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop"
authors:
  - "Tanmay Sah"
  - "Dolly Sah"
  - "Harshul Jain"
  - "Tanya Sah"
  - "Saroj Pradhan"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2611.39968"
doi: null
source: "https://arxiv.org/abs/2611.39968"
version_reviewed: "v1 (29 Nov 2026; first listed Tue 1 Dec), arXiv HTML read (setup, gain decomposition, measure-then-revise, results, comparison with uniform effort, conclusion)"
topics:
  - "autoresearch-experiment-selection"
  - "model-vs-harness"
  - "harness-self-improvement"
  - "test-time-compute-routing"
  - "evaluation-noise"
seed_rank: 2781
seed_batch: "frontier-2026-12-02"
reviewed: "2026-12-02"
pool: "agents"
relevance_score: 8
cites:
  - title: "Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop"
    url: "https://arxiv.org/abs/2611.39968"
    year: 2026
    arxiv: "2611.39968"
    doi: null
  - title: "Harness-Delta Attribution: Dissecting Gains From Harness Evolution"
    url: "https://arxiv.org/abs/2610.22466"
    year: 2026
    arxiv: "2610.22466"
    doi: null
  - title: "Language Model Harnesses Can Be Compositional Generalizers"
    url: "https://arxiv.org/abs/2611.28298"
    year: 2026
    arxiv: "2611.28298"
    doi: null
  - title: "Meta-Harness: End-to-End Optimization of Model Harnesses"
    url: "https://arxiv.org/abs/2603.28052"
    year: 2026
    arxiv: "2603.28052"
    doi: null
  - title: "Auditing the Product, Not the Recursion: The Evaluation Evidence Behind Recursive Self-Improvement Claims"
    url: "https://arxiv.org/abs/2610.27610"
    year: 2026
    arxiv: "2610.27610"
    doi: null
  - title: "Large Language Monkeys: Scaling Inference Compute with Repeated Sampling"
    url: "https://arxiv.org/abs/2407.21787"
    year: 2024
    arxiv: "2407.21787"
    doi: null
see:
  - "2363-harness-delta-attribution-dissecting-gains-from-harness-evolution"
  - "2706-language-model-harnesses-can-be-compositional-generalizers"
---

# Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop

## One-sentence takeaway

Across 75 full-loop runs, 966 harnesses and over 445,000 τ-bench conversations scored on unseen tasks under a 2× output-token budget, prompt guidelines and guards evolved by a harness self-improvement loop do not generalize (−3.0 to +0.2 pp), executable compute routers that choose reasoning effort do (172/180 beat the root), and feeding measured per-tier token costs back into revision cuts budget violations from 38/72 to 2/72 and doubles mean held-out gain (11.6 ± 2.9 vs 5.4 ± 6.4 pp).

## Why it matters here

This is the most careful audit so far of what an automated harness-improvement (autoresearch) loop actually buys once you hold out tasks, cap cost and account for noise, which is exactly the rehearsal/selection discipline Broadside wants. Three reusable tools: a **gain decomposition** (shipped gain = ceiling − cap loss − selection loss) that says *where* a loop leaks; a measured noise floor (63% of tasks flip across rollouts of an unchanged harness; single-seed held-out SE ≈ 3.5 pp); and the **measure-then-revise** pattern (screen on one rollout, revise from per-tier telemetry instead of discard-and-resample). The sobering result also matters: evolved routers *match* uniform medium effort rather than beat it, so here the loop is automated compute calibration, not new capability. It extends 2363 (Harness-Delta Attribution) and 2706 (harnesses as compositional generalizers), and complements 2757 (self-regression tests for evolving skills). These bridges are this card's reading.

## Key ideas

- **Setup.** Frozen executor gpt-oss-120b (temp 0) served on vLLM on one H100, gpt-oss-120b customer simulator, τ-bench retail with a 50-task search split and a disjoint 65-task held-out split, 3 rollouts per task, 4 search rounds × 3 candidates; budget B = 2× the root harness's mean output tokens on search tasks. Five proposers: Gemini 4 Argon, Gemini 3.8 Flash, DeepSeek V4.1 Flash, GLM-5.2 and GLM-5.3.
- **What fails.** Concise or extended guidelines and Python pre-write guards (`check(tool, args, ctx)`) give −3.0 to +0.2 pp on unseen tasks.
- **What generalizes.** Two-stage compute routers that set reasoning effort before generation and before tool execution: 95.6% (172/180) beat the root on held-out tasks with unconstrained ceilings of 12.0–16.1 pp, but 60.6% (109/180) exceed the budget (high-effort turns cost about 673 output tokens vs 255 for medium, ≈2.6×).
- **Measure-then-revise.** Cost-screen each draft on one rollout of the 50 search tasks and revise over-budget routers from measured per-level token use; across six GLM-5.3 seeds, violations fall 38/72 → 2/72, wasted search episodes fall 53%, and all six seeds gain on held-out tasks.
- **Reality check.** Best individual router +15.9 pp at 1.66× tokens; method mean +11.6 pp at 1.79× vs uniform medium effort +9.1 pp at 1.64×, with no significant accuracy difference on the 65 held-out tasks (49.7% vs 48.2%, t = 0.80). Stronger proposers get most of their gain in round one; later rounds mostly buy budget compliance.

## Caveats

One domain family (τ-bench retail, with airline as a transfer check), one executor model, and a small held-out set (65 tasks), so per-seed numbers are noisy by the paper's own estimate. The headline comparison is against discard-and-resample, and the honest bottom line is parity with a hand-set uniform-effort baseline. The code repository named in the paper (github.com/tradertanmay/measure-then-revise) returned 404 when I checked on 2026-12-02, so it is not linked below. Independent researchers; model names are the versions the paper reports.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.39968
- PDF: https://arxiv.org/pdf/2611.39968
- HTML full text: https://arxiv.org/html/2611.39968
