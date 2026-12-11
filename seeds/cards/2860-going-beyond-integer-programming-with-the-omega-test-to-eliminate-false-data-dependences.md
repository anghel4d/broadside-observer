---
title: "Going beyond Integer Programming with the Omega Test to Eliminate False Data Dependences"
authors:
  - "William Pugh"
  - "David Wonnacott"
year: 1992
venue: "University of Maryland CS-TR-3191 / UMIACS-TR-93-132 (December 1992), the revised version of the PLDI '92 paper \"Eliminating False Data Dependences using the Omega Test\" (pp. 140–151); journal version IEEE Transactions on Parallel and Distributed Systems 6(2):204–211, 1995"
arxiv: null
doi: "10.1109/71.342135"
source: "https://api.drum.lib.umd.edu/server/api/core/bitstreams/e6543c92-cc34-4d4c-9bbe-961dd54e325c/content"
version_reviewed: "UMD DRUM technical-report PDF (CS-TR-3191, 17 pages), read in full: introduction, dependence differences (2), the Omega test's projection, real/dark shadows and splintering (3, 3.1), the decidable Presburger subclass (3.2), gist computation, implication checks and combined projection+gist (3.3), array kills, covering, terminating and refinement with their formulae and quick tests (4), symbolic dependence analysis and the user dialog (5), availability and conclusions. The CACM 1992 Omega test paper itself was not read (ACM DL returns 403 to the box)"
topics:
  - "dependence-analysis"
  - "omega-test"
  - "presburger-arithmetic"
  - "fourier-motzkin"
  - "array-dataflow"
  - "array-privatization"
  - "parallelizing-compilers"
  - "array-languages"
seed_rank: 2860
seed_batch: "archive-2026-12-12"
reviewed: "2026-12-12"
pool: "languages"
relevance_score: 8
lineage: array-languages
cites:
  - title: "A practical algorithm for exact array dependence analysis"
    url: "https://doi.org/10.1145/135226.135233"
    year: 1992
    arxiv: null
    doi: "10.1145/135226.135233"
  - title: "Dataflow analysis of array and scalar references"
    url: "https://doi.org/10.1007/BF01407931"
    year: 1991
    arxiv: null
    doi: "10.1007/BF01407931"
  - title: "Array-data flow analysis and its use in array privatization"
    url: "https://doi.org/10.1145/158511.158515"
    year: 1993
    arxiv: null
    doi: "10.1145/158511.158515"
  - title: "Fourier-Motzkin elimination and its dual"
    url: "https://doi.org/10.1016/0097-3165(73)90004-6"
    year: 1973
    arxiv: null
    doi: "10.1016/0097-3165(73)90004-6"
  - title: "Eliminating false data dependences using the Omega test (PLDI '92)"
    url: "https://doi.org/10.1145/143095.143129"
    year: 1992
    arxiv: null
    doi: "10.1145/143095.143129"
see:
  - "2816-the-implementation-and-evaluation-of-fusion-and-contraction-in-array-languages"
  - "1133-redundant-array-computation-elimination"
  - "1568-ssa-is-functional-programming"
  - "1666-vector-models-for-data-parallel-computing"
---

# Going beyond Integer Programming with the Omega Test to Eliminate False Data Dependences

## One-sentence takeaway

Pugh and Wonnacott turn the Omega test (Fourier–Motzkin elimination extended to integers, with "real" and "dark" shadows) from a yes/no dependence decider into a small decision procedure for a useful slice of Presburger arithmetic, add a *gist* operator ("what does `p` say that `q` doesn't already?"), and use both to separate value-based (real data-flow) dependences from memory-based ones through kill/cover/terminate/refine tests, and to tell the programmer the exact, non-trivial condition under which a dependence exists — for example "is `Q[a] ≠ Q[b]` for all `1 ≤ a < b ≤ n`?" for an index array.

## Why it matters here

This is the open-access stand-in for the Archive hand-off's top pick (Pugh's 1992 CACM Omega test paper, still behind an ACM DL 403): it restates how the Omega test works and then shows what it is *for*. For ano, two parts carry over directly, in my reading. First, the memory-based vs value-based split is exactly what decides whether an ano compiler may privatize, rename or expand a temporary array (and so fuse or parallelize), rather than keeping a false ordering edge because a buffer was reused. Second, the gist-driven dialog is a model for compiler diagnostics: instead of "cannot parallelize", report the single interesting fact that would make it legal (a scatter `A[Q[i]] := …` is parallel iff `Q` is injective on the range; the paper's dialog asks precisely that). The same red/black "project then gist" machinery is the ancestor of today's integer-set libraries, so it is also the right background for any polyhedral-style lowering of ano loops. These ano bridges are this card's reading, not the authors'.

## Key ideas

- **Projection is the primitive.** Projecting a constraint set onto some variables gives its "shadow" with the same integer solutions for those variables. For a lower bound `α ≤ bz` and an upper bound `az ≤ β` (positive integers `a`, `b`), Fourier–Motzkin gives the *real shadow* `aα ≤ bβ`; the Omega test adds the *dark shadow* `aα + (a−1)(b−1) ≤ bβ`, which guarantees an integer `z`. When `a = 1` or `b = 1` both coincide and the projection is exact. Otherwise the result may *splinter* into a dark shadow `S0`, a few extra problems `S1…Sp`, and a real shadow `T` with `∪Si ⊆ π(S) ⊆ T`; the authors report that in practice it rarely splinters and `p` is small.
- **A decidable working subclass.** With satisfiability, projection (embedded `∃`) and an implication test, they decide formulas such as `∀x ∃y. p`, `∀x (∃y. p) ⇒ (∃z. q)` (when the `z` projection does not splinter) and `∀x. ¬p ∨ q ∨ ¬r` for conjunctions `p, q, r` of affine constraints.
- **Gist.** `gist p given q` is a minimal subset of `p`'s constraints with `gist ∧ q = p ∧ q`; `q ⇒ p` iff the gist is `True`. The naive algorithm needs many satisfiability tests, so they apply cheap checks first: a constraint of `p` implied by one other constraint is redundant; a variable with an upper (lower) bound in `p` but none in `q` forces one of those bounds into the gist; a constraint with no partner whose normal has a positive inner product with its own must be in the gist; one implied by two others is redundant. These often settle the gist outright. Projection and gist are fused by tagging `p`'s constraints red and `q`'s black, so combining red with black yields red.
- **Value-based dependences.** A flow dependence is *dead* if an intervening write kills it. Four analyses, each a Presburger formula over iteration vectors and symbolic constants: *kill* (B overwrites everything A→C carries before C reads it), *cover* (a write fully precedes and overwrites a later access, so earlier sources are killed), *terminate* (a write later overwrites everything A touched) and *refine* (e.g. `(0+,1)` refined to `(0,1)`). Pairs are tested deepest shared loop nest first so covers and terminators let whole tests be skipped, with quick necessary-condition tests before the general kill test.
- **Symbolic dependences and dialog.** The condition for a dependence to exist is reported as `gist q given p`, where `p` holds what is already known (program facts, user assertions, "the carrying loop runs more than once"). Index-array values and non-linear terms become fresh uninterpreted symbols (`i*j` is treated like `Q[i,j]`), which yields questions like the injectivity query above; the user may instead assert "strictly increasing" or "permutation".
- **Positioning.** They describe Feautrier's exact array data-flow method as roughly 100× more expensive than theirs and limited to static-control programs, and credit Maydan, Amarasinghe and Lam with a fast special case of it. The implementation (with Wolfe's *tiny* tool) was released by ftp.

## Caveats

This technical-report version contains no timing tables; its "suitable for production compilers" claim rests on the authors' experience and on the CACM paper, whose abstract reports average direction-vector times under 500 µs per array pair on a 12-MIPS workstation (that paper was not read in full here). Presburger arithmetic is doubly exponential in the worst case and splintering can explode, so the method is practical because real loop nests are small and affine; kills by a *combination* of several writes were left to later work, as was refinement detail (deferred to the PLDI version). It is a Fortran-loop world: ano's whole-array operators make most dependences explicit by construction, so the payoff is in explicit indexing, scatters and user loops, not everywhere (my reading).

## Links

- PDF (UMD DRUM, CS-TR-3191, as read): https://api.drum.lib.umd.edu/server/api/core/bitstreams/e6543c92-cc34-4d4c-9bbe-961dd54e325c/content
- DRUM record: https://hdl.handle.net/1903/605
- Journal version DOI (IEEE TPDS 1995): https://doi.org/10.1109/71.342135
- PLDI '92 version DOI: https://doi.org/10.1145/143095.143129
- Omega test paper ("A practical algorithm for exact array dependence analysis", CACM 35(8), 1992) DOI: https://doi.org/10.1145/135226.135233
- Omega Project page (University of Maryland): https://www.cs.umd.edu/projects/omega/
