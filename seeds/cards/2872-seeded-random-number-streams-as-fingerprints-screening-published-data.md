---
title: "Seeded random-number streams as fingerprints: screening published data for np.random.seed(42)"
authors:
  - "Derik Kauffman (Blacklight)"
  - "Dan Elton (Metascience Observatory)"
year: 2026
venue: "Blacklight research post and More Is Different (Substack) post, both 10 Dec 2026; rngdetect open-source tool (Apache-2.0)"
arxiv: null
doi: null
source: "https://blacklight.science/posts/papers-report-rng-data/"
version_reviewed: "Blacklight post (full text, 10 Dec 2026), Elton's More Is Different post (method, scale, hit rates and case discussion, 10 Dec 2026), rngdetect README (method, tiers, generator and seed coverage) at the default branch on 12 Dec 2026"
topics:
  - "research-integrity"
  - "pseudorandom-number-generators"
  - "forensic-metascience"
  - "sequence-matching"
  - "affine-invariant-fingerprints"
  - "determinism"
seed_rank: 2872
seed_batch: "curiosity-2026-12-13"
reviewed: "2026-12-12"
pool: "engines"
relevance_score: 7
cites:
  - title: "Hundreds of papers report randomly generated numbers as data"
    url: "https://blacklight.science/posts/papers-report-rng-data/"
    year: 2026
    arxiv: null
    doi: null
  - title: "Detecting unreported random number generator usage in scientific papers and datasets"
    url: "https://moreisdifferent.blog/p/detecting-random-number-generator"
    year: 2026
    arxiv: null
    doi: null
  - title: "rngdetect: screen published tables, spreadsheets and figures for values reproduced by seeded random-number generators"
    url: "https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector"
    year: 2026
    arxiv: null
    doi: null
  - title: "Mersenne twister: a 623-dimensionally equidistributed uniform pseudo-random number generator"
    url: "https://doi.org/10.1145/272991.272995"
    year: 1998
    arxiv: null
    doi: "10.1145/272991.272995"
see: []
---

# Seeded random-number streams as fingerprints: screening published data for np.random.seed(42)

## One-sentence takeaway

A seeded PRNG always emits the same stream, so "measured" numbers that are really `loc + scale · randn()` after `np.random.seed(42)` (or MATLAB's default `rng`, or R's `set.seed(1)`) can be identified exactly, up to an affine map. Blacklight scanned the source data of over a million papers and published 500 with generator output presented as data. Dan Elton open-sourced `rngdetect`, which screens figures, tables and supplements against 18 generators at 1,105 seeds, and reported about 419 more from roughly eight million Europe PMC papers.

## Why it's lovely

It is a perfect odd algorithm. A plotted coordinate is a + b·value and a normal draw is loc + scale·z, so the observed sequence is a straight-line image of the generator's *standard* stream. Four consecutive values give a fingerprint that ignores scale and offset, essentially ratios of differences. That fingerprint is looked up in a precomputed index of streams, then verified by least squares and grown into a block. Vector-graphics PDFs help, because plotting libraries write markers in data order and PDF and SVG preserve it. A match must carry at least 10 bits of evidence beyond the size of the search, so the false-alarm rate is explicit. In one worked example the deposited values match a seed-42 recipe to 14 decimal places, which Blacklight puts at odds of about 1 in 10²⁰⁰. The story began with an anonymous PubPeer comment that reverse-engineered a four-part seed-42 recipe from a single figure.

For GRID COMMAND it is the dark mirror of a design choice the library already holds. Deterministic lockstep and replays are "orders plus a seed" (cards 016, 027, 2695): same seed, same stream, same game. This shows how identifying that property is. A seeded stream is a signature that anyone holding the generator can recognise from a handful of samples, through any affine rescaling. That is worth remembering for anything where a seeded RNG's output is visible to players, such as loot or matchmaking. The game-side reading is mine.

## Key ideas

- **Pipeline (rngdetect README).** Extract ordered sequences from figure markers, table columns and data files. Match up to scale and offset with 4-value fingerprints and an index (about 12 GB for the full build). Then run passes for rounded columns, shuffled or sorted values, raster images, trend-plus-noise and unordered scatter.
- **Coverage.** NumPy legacy and `Generator` (PCG64, MT19937), Python `random`, R, MATLAB (including legacy generators), Stata, SPSS, and Excel VBA and Analysis ToolPak. Seeds 0–1023 plus the ones people type (42, 123, 1234, years and so on), with uniform and normal draws at any location and scale.
- **Tiers.** Tier 1 is an ordered match on a data axis with at least 20 points and at least 30 spare bits. Tier 3 is jitter-axis hits, where a seeded jitter is legitimate.
- **Scale and rates.** Elton's run took about 8–9 days on one RTX 5090. He reports 419 top-level findings (77 from tables, 237 from supplements, 105 from vector graphics), about 5 per 100,000 papers, of which about 30 he had reviewed personally. Blacklight scans deeper (more seeds and generators). It estimates that over 1% of empirical papers contain generated numbers presented as data, and says the rate has doubled in the past year.
- **Most matches are innocent.** Disclosed simulations, plotting jitter and proteomics imputation are set aside. A hit shows *where* numbers came from, not intent.

## Caveats

These are a company announcement, a Substack post and a GitHub tool, not peer-reviewed papers. The headline counts are the authors' own, and Elton's list is "screened in" by AI with only about 30 reviewed by hand. Both posts name individual papers. This card deliberately does not repeat any accusation; follow the sources for specifics. Blacklight is a research-integrity company with a commercial interest, and both efforts are funded through Lightcone Commons. The README recommends having an AI agent review hits, which is itself a source of error. The detection only covers listed generators and seeds, so negatives mean little. The lockstep and loot framing is mine.

## Links

- Blacklight post: https://blacklight.science/posts/papers-report-rng-data/
- Dan Elton, More Is Different post: https://moreisdifferent.blog/p/detecting-random-number-generator
- rngdetect (Apache-2.0): https://github.com/The-Metascience-Observatory/metascience-observatory-rng-detector
- Matsumoto–Nishimura, Mersenne twister (ACM TOMACS 1998), DOI: https://doi.org/10.1145/272991.272995
