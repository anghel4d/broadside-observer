---
title: "False computer-checked proofs"
authors:
  - "D. J. Bernstein"
year: 2026
venue: "Web page, cr.yp.to/proofs (version 20261125)"
arxiv: null
doi: null
source: "https://cr.yp.to/proofs/falseccp.html"
version_reviewed: "web page labelled \"Version 20261125\", fetched 2026-11-28"
topics:
  - "proof-assistants"
  - "trusted-computing-base"
  - "soundness-bugs"
  - "formal-verification"
  - "provenance"
seed_rank: 2743
seed_batch: "curiosity-2026-11-29"
reviewed: "2026-11-28"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "False computer-checked proofs"
    url: "https://cr.yp.to/proofs/falseccp.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "Broken proofs and broken provers (Lawrence C. Paulson, blog, 15 Jan 2026)"
    url: "https://lawrencecpaulson.github.io/2026/01/15/Broken_proofs.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "In search of falsehood (Tristan Stérin, blog)"
    url: "https://tristan.st/blog/in_search_of_falsehood"
    year: 2026
    arxiv: null
    doi: null
  - title: "Who watches the provers? (Leonardo de Moura, blog, 16 Mar 2026)"
    url: "https://leodemoura.github.io/blog/2026-3-16-who-watches-the-provers/"
    year: 2026
    arxiv: null
    doi: null
  - title: "Towards self-verification of HOL Light (John Harrison)"
    url: "https://www.cl.cam.ac.uk/~jrh13/papers/holhol.pdf"
    year: 2006
    arxiv: null
    doi: null
  - title: "Candle: A Verified Implementation of HOL Light (ITP 2022)"
    url: "https://cakeml.org/itp22-candle.pdf"
    year: 2022
    arxiv: null
    doi: "10.4230/LIPIcs.ITP.2022.1"
  - title: "Reflections on Trusting Trust"
    url: "https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf"
    year: 1984
    arxiv: null
    doi: null
see:
  - "1816-reflections-on-trusting-trust"
---

# False computer-checked proofs

## One-sentence takeaway

Bernstein keeps a dated, archived list of reported soundness bugs in the major proof checkers (HOL Light 3, Mizar 7, Metamath 9, Isabelle 20, Lean 3/4 23, HOL98/HOL4 24, Coq/Rocq 111). The point is that "Lean-verified" is a claim about a large trusted computing base, not a certificate of truth.

## Why it's lovely

It is a security person's audit of mathematics' new trust anchor. The page is just a sorted list of dated bug reports, each with a Wayback Machine link, plus a few paragraphs of advice. It arrives in a month when the library has carded several headline results whose main credential is a Lean formalization (2708 VP ≠ VNP, 2728-2732 from the OpenAI and AI-assisted batch), so it is the right counterweight to file next to them. The advice is engineering advice. Keep the trusted base small: HOL Light's kernel is about 400 lines, but the size says nothing about how carefully it was reviewed or about bugs in the host language. Run proofs through several checkers in isolated environments, while noting that checkers sometimes share bugs. Best of all, prove the checker itself, as was done for a close translation of the HOL Light kernel in 2006 and for the Candle clone in 2022. The Broadside bridge is provenance-first memory: a stored claim should record which checker accepted it, with which options (the list excludes Lean's `native_decide` and Coq's `coqchk` from default usage), and should stay revisable when the checker turns out to have a bug.

## Key ideas

- **Counts by system (default usage).** HOL Light 3 (not Candle), Mizar 7 (not mizar-rs), Metamath 9 (not mmverify.py), Isabelle 20, Lean 3/Lean 4 23 (not nanoda; `native_decide` excluded), HOL98/HOL4 24 (not the experimental kernel), Coq/Rocq 111 (not coqchk/rocqchk). Many of the reports are from 2026.
- **Scope.** Bernstein says the list covers more soundness bugs than 2026 Paulson and 2026 Stérin and, as far as he knows, includes every bug they mention. It leaves out user-interface vulnerabilities, which can mislead a user about what was proved just as effectively (see 2016 Adams).
- **Small TCB is necessary, not sufficient.** Line count does not measure review depth or language-level bugs.
- **Defence in depth.** Multiple independent checkers help, especially if they share an input language, but shared bugs exist.
- **Verified checkers.** A proof of a near-copy of the HOL Light kernel (2006, checked in HOL Light, assuming a large cardinal; V_{ω+ω} suffices). Candle (2022, proved in HOL4, assuming the CPU implements its instructions as expected). A verified standalone OpenTheory checker (2022). He still wants these binaries simplified, because each one is trusted on the word of another large binary.

## Caveats

This is a curated list, not a paper. Bernstein says he has "probably missed some reports", and the counts depend on what he treats as a soundness bug and on which configurations he counts as default usage. Raw counts are not comparable across systems: they reflect user base, age and bug-tracking culture as much as kernel quality, and Coq's 111 includes many reports from 2026. I read the page text and its references list. I did not open the individual bug reports.

## Links

- Page: https://cr.yp.to/proofs/falseccp.html
- Paulson, "Broken proofs and broken provers" (2026): https://lawrencecpaulson.github.io/2026/01/15/Broken_proofs.html
- Stérin, "In search of falsehood": https://tristan.st/blog/in_search_of_falsehood
- de Moura, "Who watches the provers?" (2026): https://leodemoura.github.io/blog/2026-3-16-who-watches-the-provers/
- Harrison, HOL Light self-verification (2006): https://www.cl.cam.ac.uk/~jrh13/papers/holhol.pdf
- Candle (ITP 2022): https://cakeml.org/itp22-candle.pdf
