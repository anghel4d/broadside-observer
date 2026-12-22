---
title: "Small Coding Agents Fail at the Edit, Not the Search: An Error Budget for Gemma 4 on Grader-Faithful Software Tasks"
authors:
  - "Harsh Patel"
year: 2026
venue: "arXiv:2612.30224, December 2026"
arxiv: "2612.30224"
doi: null
source: "https://arxiv.org/abs/2612.30224"
version_reviewed: "arXiv abstract and selected passages of the HTML full text"
topics:
  - "coding-agents"
  - "small-models"
  - "evaluation"
  - "error-analysis"
seed_rank: 2939
seed_batch: "frontier-2026-12-22"
reviewed: "2026-12-22"
pool: "agents"
relevance_score: 8
cites: []
see: []
---

# Small Coding Agents Fail at the Edit, Not the Search: An Error Budget for Gemma 4 on Grader-Faithful Software Tasks

## One-sentence takeaway

For Gemma 4 E2B/E4B on 100 repository tasks, the main loss is writing the fix, not finding where it goes, especially when the fix touches several places.

## Why it matters here

It says where to spend effort in a local-model harness: multi-site edit writing and better tests for candidate selection, more than code navigation at this repository size.

## Key ideas

- Every candidate patch (about 50 per task) is graded against held-out tests to build an error budget.
- E4B: 23 solved by the agent's own patch, +7 from test-time selection, 7 correct but not selected, 63 with no correct candidate.
- Correct fixes for 57% of single-site tasks vs 18% of multi-site; LoRA on a few hundred examples does not move this.
- Also documents seven silent failure modes in the competition's offline evaluation kit and a LoRA attention-mask mismatch.

## Caveats

Single author; small and mid-sized Python libraries (median 31.5 source files) the model may have seen; one model family; pools and fine-tuning arms run once.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.30224
- PDF: https://arxiv.org/pdf/2612.30224
