---
title: "Perfect rhythmic tilings"
authors:
  - "Hubert Grochowski"
  - "Jarosław Grytczuk"
  - "Jakub Przybyło"
year: 2026
venue: "arXiv preprint (math.CO), 16 Dec 2026"
arxiv: "2612.27446"
doi: null
source: "https://arxiv.org/abs/2612.27446"
version_reviewed: "v1 (16 Dec 2026): abstract; Section 1.1 (Johnson's puzzle and history, Figure 1); the statement of results; the closing counterexample remark; the declaration on AI use; references. The absorption and matching proofs (Sections 3-6) skimmed only"
topics:
  - "rhythmic-tilings"
  - "arithmetic-progressions"
  - "skolem-langford-sequences"
  - "absorption-method"
  - "music-and-mathematics"
seed_rank: 2919
seed_batch: "curiosity-2026-12-19"
reviewed: "2026-12-18"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Perfect rhythmic tilings"
    url: "https://doi.org/10.1353/pnm.2011.0015"
    year: 2011
    arxiv: null
    doi: "10.1353/pnm.2011.0015"
  - title: "A survey of Skolem-type sequences and Rosa's use of them"
    url: "https://doi.org/10.2478/s12175-008-0110-3"
    year: 2009
    arxiv: null
    doi: "10.2478/s12175-008-0110-3"
  - title: "Packing arithmetic progressions"
    url: "https://arxiv.org/abs/2603.02786"
    year: 2026
    arxiv: "2603.02786"
    doi: null
see: []
---

# Perfect rhythmic tilings

## One-sentence takeaway

Tom Johnson's "perfect rhythmic tiling" puzzle (split kn beats among n voices, each voice playing k evenly spaced notes at a tempo of its own, every beat played exactly once) has a solution for every fixed k and all sufficiently large n, which answers his question about quintuplets and sextuplets in the affirmative for large n, and the paper pins down exactly which difference sets are achievable.

## Why it's lovely

This is a piece of minimalist music that turned into a theorem. The composer Tom Johnson posed it in a 2004 IRCAM lecture: line up kn beats, hand them to n voices, give each voice k notes at a steady tempo, and forbid two voices from sharing a tempo. For triplets, solutions are plentiful (more than 9 · 10⁹ for n = 19). For quadruplets none exist for n ≤ 7, and the first example, on 60 beats, was found in 2004 by Ekhad and Pudwell and independently by three readers of Pour la Science. Johnson then asked about quintuplets and sextuplets, and the question sat open for over twenty years.

The answer is a clean arithmetic criterion rather than a one-off construction: for k ≥ 2 and large n, a set of n differences within {1, …, ⌊(1+ε)n⌋} is the difference set of some tiling if and only if, for every prime power p^j dividing k, the number of differences divisible by p^j is divisible by p. The same machinery settles Levine's 1968 conjecture on perfect 3-sequences for large orders and Nordh's conjecture on perfect Skolem sets. The ingredients are a lovely mix: explicit harmonic weights, Kahn's matching theorem and absorbers built on Montgomery's robust bipartite graphs. The bridge (mine): it is a clean example of packing independent periodic schedules into one timeline with no collisions, the shape of staggered tick or animation scheduling, and a reminder that the existence question can be easy while the explicit-small-n question stays hard.

## Key ideas

- **Setting.** Partition {1, …, kn} into n arithmetic progressions A(a, d) = {a, a + d, …, a + (k−1)d} of length k with pairwise distinct differences d.
- **Existence.** For every fixed k ≥ 2 such tilings exist for all sufficiently large n. This was open even for k = 3 as posed by Alon, Dębski, Grytczuk and Przybyło.
- **Characterization.** For every k there is ε > 0 such that, for large n, an n-element set D ⊆ {1, …, ⌊(1+ε)n⌋} is a difference set of a tiling iff, for each prime power p^j | k (j ≥ 1), the number of elements of D divisible by p^j is divisible by p.
- **Optimal span.** For large n the least possible largest difference is n plus an explicit periodic correction bounded by B_k = max over p^a ∥ k of a(p − 1), and that bound is sharp.
- **Skolem/Langford.** Skolem- and Langford-type sequences of every fixed multiplicity k exist for all sufficiently large admissible orders; k = 3 gives Levine's 1968 conjecture for large orders and k = 2 gives Nordh's conjecture in the stated range.
- **Limits.** The natural "congruence and density" analogue of the characterization fails for every k ≥ 3: the closing remark gives an example (k = 3, n = 19) where a set differing from [n] in only two differences still admits no tiling.

## Caveats

- Existence is only for sufficiently large n, with no explicit threshold in what I read. The paper does not produce a perfect tiling for k = 5 or k = 6 at a concrete small n, so Johnson's practical question (a playable quintuplet tiling) is not answered by an example here.
- A 2026 arXiv preprint, not refereed. I read the abstract, the introduction and the statements, and skimmed the proofs (absorption, matching and the residue-profile lattice).
- AI use, from the paper's declaration: the authors used ChatGPT Astra (OpenAI), which "assisted in developing the full argument and in the analysis of the literature", including a Chinese-language paper by Chen, and Claude (Anthropic) for writing and editing; the authors state they checked all results and take responsibility.
- The scheduling remark in "Why it's lovely" is my analogy, not a claim of the paper.

## Links

- arXiv: https://arxiv.org/abs/2612.27446
- PDF: https://arxiv.org/pdf/2612.27446
- Davalan, Perfect rhythmic tilings (Perspectives of New Music 49(2), 2011), DOI: https://doi.org/10.1353/pnm.2011.0015
- Ekhad–Pudwell quadruplet tiling and Johnson's message: https://sites.math.rutgers.edu/~zeilberg/mamarim/mamarimhtml/johnson.html
- Alon–Dębski–Grytczuk–Przybyło, Packing arithmetic progressions: https://arxiv.org/abs/2603.02786
