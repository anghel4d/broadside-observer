---
title: "Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries"
authors:
  - "Xing Zhang"
  - "Guanghui Wang"
  - "Yanwei Cui"
  - "Ziyuan Li"
  - "Wei Qiu"
  - "Fangwei Han"
  - "Bing Zhu"
  - "Peiyang He"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.38463"
doi: null
source: "https://arxiv.org/abs/2612.38463"
version_reviewed: "arXiv v1 PDF. Abstract, introduction, related work, diagnosis section excerpt, method appendix excerpts, limitations and conclusion"
topics:
  - "continual-agent-skills"
  - "skill-libraries"
  - "llm-judges"
  - "sequential-testing"
  - "agent-evaluation"
seed_rank: 2954
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "agents"
relevance_score: 8
---

# Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries

## One-sentence takeaway

Harmful skills can survive indefinitely in a self-evolving skill library because sparse routing dilutes their signal and a biased LLM judge masks their failures; PAWL fixes this by randomly withholding each skill and deciding with anytime-valid confidence bounds.

## Why it matters here

Any agent that writes and keeps its own skills, including the ones used for this radar, needs a retirement rule that measures each skill's contribution on the tasks where it is actually used, against a no-skill reference.

## Key ideas

- A score averaged over all tasks is bounded by the skill's exposure fraction, so a fixed negative cutoff can become unreachable.
- Optimistic judge feedback can shrink or shift the measured effect; where zero stays meaningful it is a better boundary than a permissive admission rule.
- PAWL: routed paired comparison with random withholding, time-uniform confidence bounds, explicit admission thresholds.
- Reported: retires 16 of 18 planted harmful skills versus 2 for the success-count baseline; admits 15 of 18 helpful synthesized coding skills and none of 18 harmful ones under simulated optimistic feedback.

## Caveats

- Guarantees assume a matched reference and a homogeneous informative judge channel; persistent offsets can retire a skill that does no harm.
- Harms were largely designed (interface and formatting changes), and natural-skill labels rest on one to thirteen screening tasks.
- Held-out results do not establish an accuracy improvement.

## Links

- Abstract: https://arxiv.org/abs/2612.38463
- PDF: https://arxiv.org/pdf/2612.38463
