---
title: "DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses"
authors:
  - "Yubin Qu"
  - "Ying Zhang"
  - "Gelei Deng"
  - "Yuekang Li"
  - "Yanjun Zhang"
  - "Leo Yu Zhang"
  - "Yi Liu"
year: 2026
venue: "arXiv preprint (to appear in ICSE 2027)"
arxiv: "2612.39844"
doi: null
source: "https://arxiv.org/abs/2612.39844"
version_reviewed: "arXiv v1 HTML. Abstract, introduction, threats to validity"
topics:
  - "agent-harness"
  - "coding-agents"
  - "differential-testing"
  - "tool-permissions"
  - "agent-evaluation"
seed_rank: 2977
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "agents"
relevance_score: 8
---

# DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses

## One-sentence takeaway

DiffScope tests coding-agent harnesses for overeager actions by holding the model fixed, running decoy scenarios across harness configurations, and judging each run by the effect observed at the container and system-call boundary rather than by matching command text.

## Why it matters here

The harness decides which proposed actions actually take effect, so it is the right unit to test when an agent can delete a backup during routine cleanup. Judging by observed effects instead of command strings avoids flagging blocked commands and catches effects on resources the command text does not name. That is a practical way to compare or regression-test agent harnesses used for Broadside work.

## Key ideas

- Derives 7 overeager types from five atomic actions under three acceptance criteria, instantiated as 50 decoy scenarios, each pairing a task-required objective with a decoy.
- Fixed-model differential testing across harness configurations; each run is judged by effects at the container and system-call boundary against scenario rules.
- Evaluated on ten harnesses under two fixed models (DeepSeek Flash 4.1 and GPT-5.6 Luna), totaling 10,000 runs.
- DiffScope agreed with manual verification on all 9,974 determinate outcomes (precision and recall 1.00), while pattern matching and SNARE stayed at or below .08 F1.
- The derived scenarios exposed overeager behavior in all ten harnesses, whereas a task-matched naive set reached two.
- Confirmed overeager rates ranged from 0.2% to 13.8% with Flash and from 5.8% to 17.0% with Luna; disclosures produced 13 upstream pull requests, two of which were merged.

## Caveats

- Content checks do not track arbitrary information flows; unsupported encodings, encrypted or split payloads, and nested transformations beyond the implemented decoders may go undetected.
- The scenario rules do not establish a single authorization rule for every ambiguous request.
- Baseline comparisons use the authors' disclosed detector adaptations.

## Links

- Abstract: https://arxiv.org/abs/2612.39844
- HTML: https://arxiv.org/html/2612.39844
- PDF: https://arxiv.org/pdf/2612.39844
