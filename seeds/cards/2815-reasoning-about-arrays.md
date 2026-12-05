---
title: "Reasoning About Arrays"
authors:
  - "John C. Reynolds"
year: 1979
venue: "Communications of the ACM 22(5), 290–299, May 1979 (preprint dated July 1977, Syracuse University)"
arxiv: null
doi: "10.1145/359104.359110"
source: "https://www.cs.cmu.edu/afs/cs/user/jcr/ftp/arrayreason.pdf"
version_reviewed: "July 1977 preprint from Reynolds's CMU ftp directory (22-page typewritten scan, no text layer), read in full from rendered page images; the CACM typeset version was not opened"
topics:
  - "arrays"
  - "program-verification"
  - "hoare-logic"
  - "interval-diagrams"
  - "partitions"
  - "binary-search"
  - "merging"
seed_rank: 2815
seed_batch: "archive-2026-12-06"
reviewed: "2026-12-06"
pool: "languages"
relevance_score: 7
lineage: programming-language-foundations
cites:
  - title: "Assigning Meanings to Programs"
    url: "https://people.eecs.berkeley.edu/~necula/Papers/FloydMeaning.pdf"
    year: 1967
    arxiv: null
    doi: null
  - title: "An Axiomatic Basis for Computer Programming"
    url: "https://doi.org/10.1145/363235.363259"
    year: 1969
    arxiv: null
    doi: "10.1145/363235.363259"
  - title: "A Discipline of Programming"
    url: "https://research.tue.nl/en/publications/a-discipline-of-programming/"
    year: 1976
    arxiv: null
    doi: null
  - title: "Proof of a Program: FIND"
    year: 1971
    arxiv: null
    doi: null
  - title: "Notes on Data Structuring (in Structured Programming)"
    year: 1972
    arxiv: null
    doi: null
  - title: "An Axiomatic Definition of the Programming Language PASCAL"
    year: 1973
    arxiv: null
    doi: null
  - title: "Some Techniques for Proving Correctness of Programs which Alter Data Structures"
    year: 1972
    arxiv: null
    doi: null
see:
  - "626-assigning-meanings-to-programs"
  - "592-an-axiomatic-basis-for-computer-programming"
  - "590-a-discipline-of-programming"
---

# Reasoning About Arrays

## One-sentence takeaway

Reynolds argues that array assertions become unreadable because first-order logic gives no array-shaped vocabulary, and he supplies one: interval and partition diagrams over subscripts, arrays treated as function values, restriction, images, pointwise-extended relations, orderings, single-point variation, rearrangement and shift equivalences, and concatenation, each with small algebraic laws. He shows they carry informal descriptions of binary search and merging, plus a short formal proof.

## Why it matters here

ano is an array language whose core moves are selections over index ranges, masked updates and reorderings. This paper is a compact algebra for exactly those moves. "Processed part / unprocessed part" invariants become one partition diagram instead of a page of quantifiers, `{X⌉S} ρ* {X⌉S'}` states "every element on this side relates to every element on that side", and "the output is a rearrangement of the input" is a named equivalence with laws rather than a permutation proof. Those could serve as the spec and test vocabulary for ano's grade/sort/rotate and selection-as-reference semantics, and the arrays-as-values stance matches a columnar store that forbids aliasing between elements. That bridge is my reading; the paper is about Algol-style programs and proofs.

## Key ideas

- **Arrays as values, not variables.** Following Hoare and Dijkstra, an array is a variable whose value is a function from an interval of subscripts to values. This "banishes the possibility of sharing or aliasing among array elements". Subscripts use round brackets to stress the function view, with `lower X` and `upper X` added to Algol 60.
- **Interval and partition diagrams.** A boxed `a|—|b` denotes the integer interval, and where the bar sits says whether each end is open or closed. A chain `a0|a1|…|an` is a logical claim that the component intervals partition the total interval. Size `#` is additive over a partition. Diagram rules (erasure, adjacent duplication, substitution) let you reason by redrawing. An interval is called regular when b − a ≥ 0 and irregular otherwise; a nonempty interval is always regular, while an empty one can be either.
- **Functional vocabulary.** Restriction `X⌉S` (subarray), image `{X}` (set of values), pointwise extension `S ρ* S'` of any relation (all pairs related, so `≠*` is not the negation of `=*`), and orderings `ord_ρ X` that cover increasing, strictly increasing, all-equal and all-distinct in one law set.
- **Assignment and equivalences.** `X(i) := e` is the whole-array assignment `X := [X | i | e]`, so Hoare's assignment axiom applies to arrays directly. Redistribution (same image), rearrangement (a bijection on subscripts) and shift (a bijection i ↦ i + s) are progressively stricter equivalences. Exchanging two elements yields a rearrangement, and a shift of an ordered array stays ordered.
- **Worked programs.** Binary search is derived from a partition-diagram invariant, and the paper notes that the argument covers the irregular `lower X > upper X` case without special-casing. A parenthetical credits S. Winograd with observing that `j := (a+b) ÷ 2` is more prone to overflow than `j := a + (b−a) ÷ 2`. Merging gets an invariant over processed and unprocessed parts of X, Y and Z and a short formal proof of the inner step.
- **Beyond one dimension.** Cartesian products of intervals ("blocks") give rows and columns as restrictions, illustrated by a saddle-point assertion. The conclusion calls the work "only a small beginning".

## Caveats

This is a notation-and-laws paper with no tooling, no mechanized checking and no performance content. It is developed almost entirely for one-dimensional integer-subscripted arrays. I read a typewritten 1977 preprint from page images. The published CACM text may differ in detail, and diagram glyphs in the scan are hard to render in plain text, so my notation above is approximate. The ano bridge is my reading.

## Links

- DOI (CACM 1979): https://doi.org/10.1145/359104.359110
- Preprint PDF (Reynolds's CMU directory, scan, as read): https://www.cs.cmu.edu/afs/cs/user/jcr/ftp/arrayreason.pdf
