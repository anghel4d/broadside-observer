---
title: "What Does a Paused Writer Cost? Exact Space Bounds for Direct CAS Publication"
authors:
  - "Iliya Jafarizadeh"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.32075"
doi: null
source: "https://arxiv.org/abs/2612.32075"
version_reviewed: "arXiv v1 PDF. Abstract, introduction, relation to prior work, limitations, conclusion and open problems"
topics:
  - "lock-free"
  - "aba"
  - "cas"
  - "memory-reclamation"
  - "formal-verification"
seed_rank: 2956
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "systems"
relevance_score: 8
---

# What Does a Paused Writer Cost? Exact Space Bounds for Direct CAS Publication

## One-sentence takeaway

For fixed buffer pools published by a single CAS, a writer stalled just before the CAS can cost both its prepared buffer and a reusable tag, and the exact minimum pool is R + f + 1 + floor(min(d, f) / T) slots.

## Why it matters here

Directly useful when sizing fixed pools behind Anoptic's lock-free publication paths: if the comparison word has enough tag bits (T > f) the extra slots vanish, so check for a wider tag before adding helper machinery. The Anoptic bridge is mine.

## Key ideas

- R roots, at most f stopped calls, T comparison identities per slot per root, d clients allowed to retain their prepared targets.
- Lower bound uses temporary reader pins to force reserved targets and exhausted identities onto disjoint slots; an issuer-only protocol matches it without helper-executed root CAS.
- ceil(log2(f+1)) free tag bits are enough for full retention; 16 bits covers f < 65,536.
- Partial Lean 4 mechanization, bounded GenMC RC11 checks, paired CPU and GPU microbenchmarks.

## Caveats

- Exactness holds only under the stated direct-CAS contract, sequential consistency and irrevocable validated reads.
- Some parameter ranges for revocable reads remain open.
- Benchmarks are synthetic, on one virtualized host and GPU.

## Links

- Abstract: https://arxiv.org/abs/2612.32075
- PDF: https://arxiv.org/pdf/2612.32075
