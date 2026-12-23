---
title: "SeQL: An Expressive Query Language for Patterns over Sequence Inverted Indexes"
authors:
  - "Christos Balaktsis"
  - "Neron Panagiotopoulos"
  - "Anastasios Gounaris"
year: 2026
venue: "arXiv:cs.DB"
arxiv: "2612.24317"
doi: null
source: "https://arxiv.org/abs/2612.24317"
topics:
  - "cep"
  - "pattern-query"
  - "inverted-index"
  - "event-logs"
  - "trigger-systems"
seed_rank: 2946
seed_batch: "craft-2026-12-23"
reviewed: "2026-12-23"
pool: "systems"
relevance_score: 7
lineage: complex-event-processing
cites: []
see: []
---

# SeQL: An Expressive Query Language for Patterns over Sequence Inverted Indexes

## One-sentence takeaway

SeQL is a regex-like pattern language over event traces that compiles each pattern into ordered activity pairs (with data conditions and forbidden in-between activities) so an inverted index can prune traces before a CEP engine validates the rest, provably preserving every answer.

## Why it matters here

GRID COMMAND's trigger/production-rule layer and replay tooling both need 'find the traces/ticks where A then B without C happened' over long sim logs; the pair-compilation trick gives index-backed pruning instead of scanning every log per query, and the forbidden-between annotation maps cleanly onto trigger negation.

## Key ideas

- Supports alternation, Kleene and optional quantifiers, attribute conditions against literals or cross-activity variables with arithmetic offsets, and position-scoped negation.
- Compilation: a pattern becomes the ordered activity pairs whose order it fixes, each annotated with data conditions and forbidden in-between activities.
- Pairs present in every match prune traces; auxiliary pairs fetch the other events validation needs; OpenCEP validates reduced traces.
- Formal grammar, match semantics and compilation, with a proof that pruning and retrieval preserve query answers.

## Caveats

- Offline log analytics framing, not an incremental/streaming trigger engine like Rete.
- Abstract gives no performance numbers.
- Reviewed from the arXiv abstract only.

## Links

- arXiv: [2612.24317](https://arxiv.org/abs/2612.24317)
- PDF: https://arxiv.org/pdf/2612.24317
