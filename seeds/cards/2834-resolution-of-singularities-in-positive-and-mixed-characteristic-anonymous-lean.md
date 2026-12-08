---
title: "Resolution of singularities in positive and mixed characteristic: an anonymous 4.5-million-line Lean development"
authors:
  - "Anonymous sender (posted by Bhargav Bhatt and János Kollár, who claim no mathematical contribution)"
year: 2026
venue: "Lean 4 archive and LLM-written expositions posted at math.ias.edu (6 Dec 2026, updated 8 Dec); unrefereed"
arxiv: null
doi: null
source: "https://www.math.ias.edu/~bhatt/resolutions/index.html"
version_reviewed: "Announcement page as updated 8 Dec 2026; overview PDF (dated 6 Dec, revised 7 Dec), contents and introduction; CBirkbeck/resolutionOfSingularities mirror README; press accounts of the Comparator runs (vibemathlab, maccus.fr)"
topics:
  - "resolution-of-singularities"
  - "algebraic-geometry"
  - "positive-characteristic"
  - "semistable-reduction"
  - "lean-formalization"
  - "ai-math-solve"
  - "formal-conjectures"
seed_rank: 2834
seed_batch: "curiosity-2026-12-09"
reviewed: "2026-12-09"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "Resolutions (announcement page and Lean archive)"
    url: "https://www.math.ias.edu/~bhatt/resolutions/index.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "An overview of the Resolution Lean project: statements and structure of the proofs"
    url: "https://www.math.ias.edu/~bhatt/resolutions/overview-2026-12-07.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "Resolution of singularities: source mirror and local verification (CBirkbeck/resolutionOfSingularities)"
    url: "https://github.com/CBirkbeck/resolutionOfSingularities"
    year: 2026
    arxiv: null
    doi: null
  - title: "Formal Conjectures: ResolutionOfSingularities.lean (revision e1528c8)"
    url: "https://github.com/google-deepmind/formal-conjectures/blob/e1528c85e79cbeb98f16943eeef9079c068c79e7/FormalConjectures/Wikipedia/ResolutionOfSingularities.lean"
    year: 2026
    arxiv: null
    doi: null
see: []
---

# Resolution of singularities in positive and mixed characteristic: an anonymous 4.5-million-line Lean development

## One-sentence takeaway

Someone who wants to stay anonymous sent Bhatt and Kollár about 4.5 million lines of Lean claiming resolution of singularities (and semistable reduction) in positive and mixed characteristic, open since Hironaka's 1964 characteristic-zero theorem; the code compiles, and a public mirror reports that it proves an independently written Formal Conjectures statement using only Lean's three standard axioms.

## Why it's lovely

Resolution in characteristic p is one of the great missing pieces of algebraic geometry: Hironaka did characteristic zero in 1964, and in positive characteristic only low dimensions were known. This claim arrives with no human paper at all. It is a Lean archive of 38,409 files in six libraries, plus PDF expositions that an LLM wrote by reading the code. The two mathematicians who posted it say plainly that they have only had a quick look at the PDFs and claim no contribution. The verification story is the delight. Within a day, Lean contributors mirrored the archive, proved the Formal Conjectures statement (written in September, before the archive existed) directly from it, ported it to current Lean and Mathlib, and set up Comparator to check the proof against separately written statements. For Broadside this is the cleanest example yet of the spec/implementation split that ano cares about: a huge artifact whose trust comes from checking it against a short statement someone else wrote, not from reading it.

## Key ideas

- **Headline claim (overview PDF, Theorem A).** For a reduced Noetherian quasi-excellent scheme X and a closed B ⊇ Sing X with empty interior, where points of positive residue characteristic in B have F-finite residue fields, a single blowup of an ideal J with V(J) ⊆ B gives π: W → X proper, W regular, π⁻¹(B) snc, and an isomorphism over the snc locus of B ("strict log resolution by one blowup").
- **Scope listed on the announcement.** Local uniformization of rank-one valuations in positive characteristic; resolution over perfect fields of positive characteristic and over F-finite fields; quasi-excellent schemes with F-finite residue fields; log principalization in mixed characteristic over complete local rings; semistable reduction over DVRs and curves; resolution in large characteristic; resolution of foliations in characteristic 0.
- **Size and structure.** Overview: 38,409 Lean files, about 4.5 million lines, libraries Desingularization (33,763 files), Foliation (3,334), LargeCharacteristic (757), ResolutionCharZero (481), Together (68), WeakFactorisation (3), on toolchain v4.33.1. Bhatt and Kollár report it compiled on their computer over several days.
- **Independent statement check.** The mirror's `Verification/FormalConjecturesResolution.lean` proves Formal Conjectures' `resolution_of_singularities` (revision e1528c8) from `Desingularization.resolutionOverPerfectField` and reports only `propext`, `Classical.choice`, `Quot.sound`. Comparator challenges cover that statement and an arithmetic analogue over Spec ℤ; a passing run on both was reported in a pull request (press accounts, 7 Dec).
- **The mirror's own warning.** "Compilation and statement verification are separate checks": definitions, hypotheses and axiom dependencies still have to be inspected by people.

## Caveats

This is a claim, not an accepted theorem. As of 8 Dec no algebraic geometer had publicly endorsed the mathematics, and there is no human-written paper. The PDFs were generated by an LLM and their authors do not guarantee they match the code. The Comparator pass was reported in pull-request descriptions on a Lean release candidate. I found no public log and did not build anything. The port to current Mathlib edited thousands of files, so what was checked is the updated code. Semistable reduction and the characteristic-zero Hironaka statements have not been checked against outside statements. Authorship, and how much of it was AI-produced, is unknown. I read the announcement, the overview's contents and introduction, and the mirror README, not the Lean sources.

## Links

- Announcement and archive: https://www.math.ias.edu/~bhatt/resolutions/index.html
- Overview PDF: https://www.math.ias.edu/~bhatt/resolutions/overview-2026-12-07.pdf
- Public mirror: https://github.com/CBirkbeck/resolutionOfSingularities
- Formal Conjectures statement: https://github.com/google-deepmind/formal-conjectures/blob/e1528c85e79cbeb98f16943eeef9079c068c79e7/FormalConjectures/Wikipedia/ResolutionOfSingularities.lean
