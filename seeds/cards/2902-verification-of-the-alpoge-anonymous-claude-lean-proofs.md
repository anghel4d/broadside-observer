---
title: "Verification of the Alpöge–Anonymous–Claude Lean proofs"
authors:
  - "Andrew Sutherland"
year: 2026
venue: "Verification pages (MIT) and readable-edition repository for Lean proofs of 41 statements published by Levent Alpöge on 7 Dec 2026, released 12 Dec 2026 and attributed to Alpöge, an anonymous collaborator and Claude"
arxiv: null
doi: null
source: "https://math.mit.edu/~drew/alpoge-anon-claude/index.html"
version_reviewed: "verification page as last updated 2026-12-16 16:08 UTC (summary, the eight checks, the 41-statement table, the 15-project table, 'How the verification went'); further-theorems page as last updated 2026-12-16 15:38 UTC (introduction and method); repository README (statements and further-theorems sections) and edits/EDITS.md (first three edits); read 16 Dec 2026"
topics:
  - "abc-conjecture"
  - "vojta-conjecture"
  - "effective-mordell"
  - "diophantine-geometry"
  - "lean-formalization"
  - "independent-verification"
  - "ai-mathematics"
seed_rank: 2902
seed_batch: "curiosity-2026-12-17"
reviewed: "2026-12-16"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "Alpöge–Anonymous–Claude Lean proofs: readable edition (GitHub repository)"
    url: "https://github.com/AndrewVSutherland/alpoge-anon-claude"
    year: 2026
    arxiv: null
    doi: null
  - title: "The further theorems (Sutherland verification page)"
    url: "https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "The 41 published statements (Lean files, statements only), L. Alpöge"
    url: "https://alpo.ge/statements_only.tar.gz"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2685-alpoge-s-lean-proof-of-the-riemann-hypothesis-and-grh-for-dirichlet-l-fu"
  - "2760-does-a-trivially-true-predicate-invalidate-a-kernel-checked-proof-alpoge"
  - "2868-the-abc-conjecture-with-an-explicit-tower-bound"
  - "2885-the-extended-riemann-hypothesis-for-dedekind-zeta-functions"
  - "2901-beal-s-conjecture-and-primes-of-order-three"
---

# Verification of the Alpöge–Anonymous–Claude Lean proofs

## One-sentence takeaway

On 7 December Levent Alpöge published 41 Lean statements (abc over ℚ and number fields, Vojta, Szpiro, effective Mordell and Faltings, Bombieri–Lang, Zilber–Pink, Serre uniformity, Skolem, ERH and more) with every proof left as `sorry`. The proofs arrived on 12 December as 14 obfuscated archives, and Andrew Sutherland's verification (run with Claude Code) reports that all 41 are proved in 15 Lean projects totalling 14.6 million lines, with all 448 checks and 50 whole-closure replays passing.

## Why it's lovely

The 12-09 Curiosity run parked this as "statements only, revisit when proofs are released". Now there is something to look at, and the shape of it is extraordinary. The release came with every identifier and module name replaced by a code such as `w911996` or `P.M00010`, so the first job was archaeology. Sutherland's edition maps all 282,317 codes to words from a dictionary inferred mostly from signatures, hand-names 2,193 declarations (504 of them by matching the names in the published statements), and regroups the files by import structure. A script reproduces every one of the 100,481 files from the original archives plus a published patch. The proof can be browsed from any of the 41 statements in an explorer.

Then there is the trust story. Lean's kernel, in default and paranoid modes, accepted every target as received. Some independent checkers stopped without rejecting anything: con-leche and con-ron declined a reflexive inductive type (certificate predicates indexed by the points of a scheme) or ran out of steps on single long proof terms, nanoda overflowed its stack, and lean4lean never finished Vojta. Each stop was traced to one declaration and fixed by an edit that changes proofs but no statement (11 such edits, plus a twelfth that the renaming needed), for example re-encoding the certificate predicates impredicatively and splitting one long term into lemmas. That is a very concrete public example of the gap between "one kernel accepts it" and "every independent checker accepts it", and of how to close it without touching meaning. It maps directly onto ano's certificate-checking ambitions; the bridge is mine.

## Key ideas

- **Scale.** 15 Lake projects on Lean v4.34.1 and Mathlib d13f23b7. Counted project by project, the proof files and their imports come to 100,327 modules and 14,579,190 lines. The largest project (Zilber–Pink) is 12,590 modules and 1,884,333 lines and took 46 min 55 s to build on a 192-core machine from prebuilt Mathlib.
- **The eight checks per proof file.** con-leche and con-ron `--compare` (the solution proves exactly the challenge's statements, standard axioms only), then re-checks of the whole solution export by Lean's default kernel, the paranoid kernel, nanoda, con-leche, con-ron, and lake comparator with those kernels as external checkers. 59 theorems in 56 proof files cover the 41 statements (15 are proved in named parts). All 448 checks pass, and so do 50 whole-closure replays by Lean's kernel and lean4lean.
- **Axioms.** Every target depends only on propext, Classical.choice and Quot.sound.
- **Further theorems.** The source proves at least 62 theorems that were not announced, including uniform bounds for preperiodic points, Frey–Mazur over ℚ with an explicit bound, bounds for rational-distance sets in the plane and Büchi's problem over ℤ. For 60 of them the edition writes standalone Mathlib-only statements and bridges; all 60 pass the eight checks (480 checks). 11 further files derive Formal Conjectures statements from them as hypotheses, among them Büchi's problem and a negative answer to the Erdős–Ulam problem.
- **Timeline.** Release received 12 Dec; checked as received 12-14 Dec; edits and readable edition 15 Dec; final names 16 Dec, after which every project was rebuilt and rechecked. Results, logs and exports carry RFC 3161 timestamps.

## Caveats

- This is a verification record, not a paper. There is no human-readable account of the mathematics, the "anonymous" collaborator is unnamed, and I did not read any of the proofs. The underlying claims, if right, would be among the biggest in number theory, so treat them as Lean-checked statements whose fidelity is still to be audited.
- Sutherland says it directly: "These checks show that Lean accepts proofs of the published statements. Whether those statements say what is intended is a separate question, not settled here." Card 2760 is the cautionary example from the same author's earlier RH archive.
- The further theorems were named and stated by the edition, not by the authors, and rest on definitions copied from the source.
- 12 edits were applied (11 for the checkers, 1 for the renaming). The page and EDITS.md say no statement of any declaration changes, and the release as received had already passed both Lean kernels, but the final passing run is on the edited, renamed tree. HN: 152 points for the verification page and 77 for the further-theorems page.

## Links

- Verification page (Sutherland, MIT): https://math.mit.edu/~drew/alpoge-anon-claude/index.html
- Further theorems: https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html
- Explorer: https://math.mit.edu/~drew/alpoge-anon-claude/explorer/
- Readable edition (GitHub): https://github.com/AndrewVSutherland/alpoge-anon-claude
- Edits: https://github.com/AndrewVSutherland/alpoge-anon-claude/blob/main/edits/EDITS.md
- Published statements (Alpöge): https://alpo.ge/statements_only.tar.gz
