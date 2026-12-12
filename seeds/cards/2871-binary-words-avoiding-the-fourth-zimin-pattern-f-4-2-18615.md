---
title: "Binary words avoiding the fourth Zimin pattern: the exact threshold f(4,2) = 18615"
authors:
  - "Mikhail Gruznov"
year: 2026
venue: "arXiv preprint (math.CO)"
arxiv: "2612.15624"
doi: null
source: "https://arxiv.org/abs/2612.15624"
version_reviewed: "v1, 9 Dec 2026, manuscript version 2.5 (abstract, Section 1 in full, the scan/blocks/path outline of Sections 3-6, Section 8 on verification, the Lean proof, the second kernel and the use of AI systems, references)"
topics:
  - "combinatorics-on-words"
  - "unavoidable-patterns"
  - "zimin-words"
  - "computer-assisted-proof"
  - "lean-formalization"
  - "proof-certificates"
  - "ai-assisted-proof"
seed_rank: 2871
seed_batch: "curiosity-2026-12-13"
reviewed: "2026-12-12"
pool: "maths-foundations"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "Binary words avoiding the fourth Zimin pattern: the exact threshold f(4,2) = 18615"
    url: "https://arxiv.org/abs/2612.15624"
    year: 2026
    arxiv: "2612.15624"
    doi: null
  - title: "Blocking sets of terms"
    url: "https://doi.org/10.1070/SM1984v047n02ABEH002647"
    year: 1984
    arxiv: null
    doi: "10.1070/SM1984v047n02ABEH002647"
  - title: "Tower-type bounds for unavoidable patterns in words"
    url: "https://arxiv.org/abs/1704.03479"
    year: 2019
    arxiv: "1704.03479"
    doi: "10.1090/tran/7751"
  - title: "On Long Words Avoiding Zimin Patterns"
    url: "https://arxiv.org/abs/1902.05540"
    year: 2019
    arxiv: "1902.05540"
    doi: "10.1007/s00224-019-09914-2"
  - title: "Bounds on Zimin word avoidance"
    url: "https://arxiv.org/abs/1409.3080"
    year: 2014
    arxiv: "1409.3080"
    doi: null
  - title: "The Lean 4 Theorem Prover and Programming Language"
    url: "https://doi.org/10.1007/978-3-030-79876-5_37"
    year: 2021
    arxiv: null
    doi: "10.1007/978-3-030-79876-5_37"
see: []
---

# Binary words avoiding the fourth Zimin pattern: the exact threshold f(4,2) = 18615

## One-sentence takeaway

The longest binary word that avoids every instance of the Zimin pattern Z₄ = x₁x₂x₁x₃x₁x₂x₁x₄x₁x₂x₁x₃x₁x₂x₁ has length exactly 18,614. Before this the bounds were 10,483 ≤ f(4,2) ≤ 236,489. The proof is a hand-written reduction plus exact integer certificates, and the whole thing is checked in Lean 4 by two independent kernels.

## Why it's lovely

Zimin words are the *universal* unavoidable patterns: a pattern with r variables is unavoidable exactly when it embeds in Z_r. So f(n,q) measures how long you can dodge inevitability, and it grows like a tower. Small values are rare jewels: f(3,2) = 29 was found by computer, and now f(4,2) = 18615. The proof idea is clean. Scan a word, recording the shortest minimal Z₃ instance (one of exactly 3,502 "labels") each time one completes. Restart just after its start, so the advances sum to the word length with no double counting. In a Z₄-free word, a label that recurs must recur with no gap, which forces the stretch between, so the scan breaks into blocks with disjoint label sets. Every avoiding word thus becomes a path in a finite graph of 139,834 arcs. Then comes the trick: **two** LP-found potential tables, neither enough alone. One forces any 18,615-path through a particular block, and the other prices every route to that block too high.

For ano this is a model of how to ship a computer-assisted result. Searches (LP, SAT local search) produce certificates whose optimality is never trusted. Only exact checking of the tables and the witness word counts. The proof is kernel-checked with `decide`, without compiled evaluation, and re-checked by nanoda, an independent Rust kernel, with SHA-256 hashes for the build inputs and the export. Pattern avoidance is also string-matching territory, which ano's tooling cares about. The engineering reading is mine.

## Key ideas

- **Theorem 1.1.** f(4,2) = 18615. Corollary: every binary word of length 18,615 contains every unavoidable pattern with at most four variables.
- **Recount of a classical input.** The paper finds m(3,2) = 3,502 minimal binary Z₃ instances, matching OEIS A262500 rather than the 7,882 in Rytter–Shur. That alone tightens the old pigeonhole upper bound to 105,089.
- **Layers.** (A) general arguments proved in the text; (B) finite facts computed exactly by a verification kit; (C) searches used only to find certificates. The paper is complete without the Lean development.
- **Two-table cut.** The first table gives constant 18,616, so a weight-18,615 path can afford a loss of at most 1, which forces it through one block. The second table's cheap arcs cannot reach that block.
- **Trust base.** Lean 4.19 with Mathlib, using only propext, Classical.choice and Quot.sound. The nanoda re-check of 422,888 declarations took 7.24 h, and the export is 510 MB.

## Caveats

This is a single-author independent-researcher preprint, unrefereed. The section on AI use is unusually detailed and candid. ChatGPT 6 Astra was the "lead model" coordinating the research. Claude Opus 5.5 and Claude Fable 5.1 contributed constructions, proof strategies, algorithms and much of the search and verification code. Claude Fable 5.2 wrote the present text and a third checking program. The Lean development was written by two models and reviewed by separate model sessions. The author chose goals, coordinated, and takes responsibility. Correctness rests on the kernel-checked proof, and the paper notes that reading four definitions and two statements is enough to compare it to the claim. It says nothing about f(4,q) for q ≥ 3 or f(n,2) for n ≥ 5. I did not rebuild the Lean proof.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.15624
- PDF: https://arxiv.org/pdf/2612.15624
- Proof, programs and Lean sources: https://github.com/Gruznov/zimin-f42
- Zimin 1984 (Math. USSR-Sb.), DOI: https://doi.org/10.1070/SM1984v047n02ABEH002647
- Conlon–Fox–Sudakov 2019 (Trans. AMS), DOI: https://doi.org/10.1090/tran/7751
- Carayol–Göller 2019 (Theory Comput. Syst.), DOI: https://doi.org/10.1007/s00224-019-09914-2
