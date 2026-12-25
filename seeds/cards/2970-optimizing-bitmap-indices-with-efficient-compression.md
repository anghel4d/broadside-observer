---
title: "Optimizing Bitmap Indices with Efficient Compression"
authors:
  - "Kesheng Wu"
  - "Ekow J. Otoo"
  - "Arie Shoshani"
year: 2006
venue: "ACM Transactions on Database Systems 31(1), pp. 1–38"
arxiv: null
doi: "10.1145/1132863.1132864"
source: "https://sdm.lbl.gov/~kewu/ps/LBNL-49626-tods.pdf"
version_reviewed: "Author accepted-manuscript PDF (LBNL-49626, marked ACM TODS preliminary release, 36 pages), read: abstract, introduction, WAH word-aligned encoding, worst-case optimality analysis for 1D range queries, and empirical evaluation vs. BBC, B-trees, and projection indices"
topics:
  - "bitmap-indices"
  - "wah-compression"
  - "bitwise-operations"
  - "columnar-storage"
  - "range-queries"
  - "data-structures"
seed_rank: 2970
seed_batch: "archive-2026-12-26"
reviewed: "2026-12-26"
pool: "systems"
relevance_score: 8
lineage: compressed-bitsets
cites:
  - title: "Byte-aligned Bitmap Compression"
    url: "https://doi.org/10.1109/DCC.1995.515586"
    year: 1995
    arxiv: null
    doi: "10.1109/DCC.1995.515586"
see:
  - "2405-better-bitmap-performance-with-roaring-bitmaps"
  - "127-c-store-a-column-oriented-dbms"
  - "2603-column-imprints-a-secondary-index-structure"
---

# Optimizing Bitmap Indices with Efficient Compression

## One-sentence takeaway

Aligning run-length bitmap compression to CPU machine words (Word-Aligned Hybrid, WAH) lets bitwise AND/OR run directly on compressed words without decompression, achieving provably output-linear `O(hits)` one-dimensional range queries even on high-cardinality attributes.

## Why it matters here

Compressed bitsets underpin columnar analytics, ECS archetype/component filtering, and inverted/spatial indexes across Anoptic and `ano`. Before Roaring Bitmaps (2405), WAH was the breakthrough showing that sacrificing a modest amount of compression ratio for strict CPU word alignment eliminates byte-level branching overhead and makes compressed bitmap indexes faster than B-trees and projection scans even on high-cardinality columns. The Anoptic/`ano` bridge is mine.

## Key ideas

- **Word-Aligned Hybrid (WAH) encoding.** Every 32-bit (or `w`-bit) machine word is tagged by its most significant bit as either a *literal word* (storing `w - 1` raw bits) or a *fill word* (storing a fill bit—0 or 1—and a count of consecutive all-zero/all-one `(w - 1)`-bit groups). No sub-word byte decoding or unaligned bit shifting is ever needed.
- **Direct compressed bitwise evaluation.** Logical AND, OR, and NOT scan two WAH streams in lockstep in time proportional to the sum of their compressed sizes, emitting fill words directly whenever a fill covers literal words in the other operand.
- **Provable `O(hits)` optimality for 1D range queries.** The authors prove that a WAH-compressed equality bitmap index answers any one-dimensional range query in worst-case time linear in the number of matching rows (matching the asymptotic optimality of the best B-tree variants), while also combining effortlessly across dimensions for multi-dimensional range queries.
- **High-cardinality viability.** Contrary to the folklore that bitmap indexes only suit low-cardinality attributes, WAH stays compact on high-cardinality columns and supports in-place multi-way OR over many sparse bitmaps in time linear in their total compressed size.
- **Empirical wins over BBC and B-trees.** On scientific (STAR high-energy physics, combustion) and synthetic datasets, WAH performs pairwise bitwise operations up to ~12× faster than Byte-aligned Bitmap Code (BBC), and answers queries faster than BBC (by ~2× on sparse high-cardinality workloads), B-trees, and projection indices.

## Caveats

- **Read-mostly / append-only sweet spot.** Like most compressed bitmap indexes, WAH shines on read-mostly or append-only data; frequent random point updates require decompressing/recompressing runs or buffering deltas.
- **Space vs. BBC and Roaring.** WAH uses more space than byte-aligned BBC (roughly 60% more in earlier dense tests) because fills must be multiples of `w - 1` bits; on very sparse or mixed-density sets, later container-based designs like Roaring Bitmaps (2405) offer both better compression and faster random access.
- **I/O-bound narrowing.** The authors note that when indices do not fit in RAM and I/O bandwidth is very slow (e.g., ~2 MB/s), BBC's smaller footprint narrows WAH's speed advantage.

## Links

- Author accepted-manuscript PDF (LBNL-49626, as read): https://sdm.lbl.gov/~kewu/ps/LBNL-49626-tods.pdf
- DOI (ACM Transactions on Database Systems): https://doi.org/10.1145/1132863.1132864
