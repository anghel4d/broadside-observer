---
title: "Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory"
authors:
  - "Okan Bulut"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2611.41619"
doi: null
source: "https://arxiv.org/abs/2611.41619"
version_reviewed: "v1 (30 Nov 2026), arXiv HTML read (abstract, design, discussion, limitations)"
topics:
  - "agent-failure-localization"
  - "model-vs-harness"
  - "agent-evaluation"
  - "item-response-theory"
  - "coding-agents"
seed_rank: 2777
seed_batch: "frontier-2026-12-02"
reviewed: "2026-12-02"
pool: "agents"
relevance_score: 9
cites:
  - title: "Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory"
    url: "https://arxiv.org/abs/2611.41619"
    year: 2026
    arxiv: "2611.41619"
    doi: null
  - title: "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
    url: "https://arxiv.org/abs/2601.11868"
    year: 2026
    arxiv: "2601.11868"
    doi: null
  - title: "Coding Agents Have Converged: Why the SWE-bench Leaderboard Can No Longer Order Its Top Entries, and What to Measure Instead"
    url: "https://arxiv.org/abs/2609.17394"
    year: 2026
    arxiv: "2609.17394"
    doi: null
  - title: "AI Agents That Matter"
    url: "https://arxiv.org/abs/2407.01502"
    year: 2024
    arxiv: "2407.01502"
    doi: null
  - title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
    url: "https://arxiv.org/abs/2310.06770"
    year: 2024
    arxiv: "2310.06770"
    doi: null
  - title: "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"
    url: "https://arxiv.org/abs/2405.15793"
    year: 2024
    arxiv: "2405.15793"
    doi: null
see:
  - "084-swe-bench-can-language-models-resolve-real-world-github-issu"
  - "001-swe-agent-agent-computer-interfaces-enable-automated-softwar"
---

# Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory

## One-sentence takeaway

Treating model, scaffold and the model–scaffold pair as crossed random effects in an explanatory item-response model shows that, wherever leaderboards actually cross models with scaffolds, the model carries 81–88% of coding-agent ability variance, the scaffold 8–14% and the pair only 4–5%, so "harness beats model" claims need designed crossings, not leaderboard readings.

## Why it matters here

This is the cleanest statistical instrument yet for the model-vs-harness question Broadside keeps circling (2759 Harness Tax, 2363 Harness-Delta Attribution, 1536 harness anatomy). It gives a variance partition with standard errors and a likelihood-ratio test of additivity rather than anecdotes, and it says exactly what data is missing: on public SWE-bench Verified, 93 of 111 models appear in only one scaffold, so the naive split (53% model / 38% scaffold / 9% pair) is confounded. For Broadside's own harness work it argues for a fixed reference scaffold run with every new model, and for adaptive testing (25 tasks recover full-benchmark ability at r = .98) as a cheap way to score harness variants. It also sits in useful tension with 2778 (Freehand), which reports harness effects of 5+ points on frontier models; both can be true because the pair term is never zero.

## Key ideas

- **Model.** A cross-classified explanatory IRT model, fitted as a generalized linear mixed model with standard software (lme4, mirt, eirm, mirtverse): model, scaffold and model×scaffold pair are crossed random effects on ability; tasks are random items whose features explain difficulty.
- **Data.** 166 public SWE-bench Verified runs (83,000 task results), 143 Terminal-Bench 2.0 runs with repeated attempts (62,682 attempts), plus simulated leaderboards for recovery checks.
- **Partition.** All SWE-bench runs: 53% model, 38% scaffold, 9% pair, but confounded. Where models and scaffolds cross: 81% model, 14% scaffold, 5% pair. Terminal-Bench 2.0 (one harness, five attempts per task): 88% model, 8% scaffold, 4% pair.
- **Additivity.** The pair term is statistically needed on both benchmarks, but small; a held-out run is predicted from its model and scaffold within 4–7 percentage points, and a model effect estimated without a fixed reference scaffold correlates .95 with its ability in that scaffold.
- **Practical advice.** Leaderboards should run a reference scaffold (e.g., mini-swe-agent) with every new model and a few strong models in every new scaffold; users should still test the model in the scaffold they deploy.

## Caveats

The data are observational and self-submitted, so teams choose models and scaffolds together and none of the effects is causal (the author's own limitation). The Rasch form fits worse than 2PL, though rankings barely change. Public tasks may be in training data. The two benchmarks differ in more than protocol, so their contrast is suggestive, not controlled. The adaptive-testing check reuses runs that also set the difficulties, which flatters it slightly. Single author; the author discloses using an AI assistant to write analysis code. I read the HTML, not every appendix table.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.41619
- PDF: https://arxiv.org/pdf/2611.41619
- Code (R package mirtverse; paper scripts in its paper-agents folder, as stated in the paper): https://github.com/okanbulut/mirtverse
