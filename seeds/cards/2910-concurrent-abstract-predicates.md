---
title: "Concurrent Abstract Predicates"
authors:
  - "Thomas Dinsdale-Young"
  - "Mike Dodds"
  - "Philippa Gardner"
  - "Matthew Parkinson"
  - "Viktor Vafeiadis"
year: 2010
venue: "Proceedings of the 24th European Conference on Object-Oriented Programming (ECOOP '10), LNCS 6183, pp. 504–528; extended version University of Cambridge Technical Report UCAM-CL-TR-777 (April 2010)"
arxiv: null
doi: "10.1007/978-3-642-14107-2_24"
source: "https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-777.pdf"
version_reviewed: "University of Cambridge technical report UCAM-CL-TR-777 (43 pages), read for the introduction, lock module specification and CAS/ticketed-lock verifications, proof system and module-hiding rule, coarse-grained and fine-grained concurrent set examples, judgement semantics and soundness theorem, and conclusions/related work; the detailed Appendix B soundness lemmas were skimmed for structure"
topics:
  - "separation-logic"
  - "concurrency-verification"
  - "capabilities"
  - "permissions"
  - "abstract-predicates"
  - "rely-guarantee"
  - "modular-reasoning"
seed_rank: 2910
seed_batch: "archive-2026-12-18"
reviewed: "2026-12-18"
pool: "languages"
relevance_score: 8
lineage: type-safety
cites:
  - title: "Linearizability: a correctness condition for concurrent objects"
    url: "https://doi.org/10.1145/78969.78972"
    year: 1990
    arxiv: null
    doi: "10.1145/78969.78972"
  - title: "Separation logic and abstraction"
    url: "https://doi.org/10.1145/1040305.1040326"
    year: 2005
    arxiv: null
    doi: "10.1145/1040305.1040326"
  - title: "A marriage of rely/guarantee and separation logic"
    url: "https://doi.org/10.1007/978-3-540-74407-8_18"
    year: 2007
    arxiv: null
    doi: "10.1007/978-3-540-74407-8_18"
  - title: "Deny-guarantee reasoning"
    url: "https://doi.org/10.1007/978-3-642-00590-9_26"
    year: 2009
    arxiv: null
    doi: "10.1007/978-3-642-00590-9_26"
  - title: "Resources, concurrency, and local reasoning"
    url: "https://doi.org/10.1016/j.tcs.2006.12.035"
    year: 2007
    arxiv: null
    doi: "10.1016/j.tcs.2006.12.035"
  - title: "The Art of Multiprocessor Programming"
    url: null
    year: 2008
    arxiv: null
    doi: null
see:
  - "203-linearizability-a-correctness-condition-for-concurrent-objec"
  - "124-the-art-of-multiprocessor-programming"
---

# Concurrent Abstract Predicates

## One-sentence takeaway

Concurrent Abstract Predicates (CAP) combines separation-logic abstract predicates with permission-governed shared regions so a concurrent module can hide its internal interference behind self-stable predicates that present a "fiction of disjointness" to clients, enabling compositional verification of layered concurrent data structures inside one program logic.

## Why it matters here

In my reading CAP is the pivotal ancestor of Iris (877) and modern capability/protocol logics for shared-memory concurrency, sitting directly between Reynolds's separation logic (134) / linearizability (203) and today's higher-order concurrent logics. For `ano`'s capability/region design and Anoptic's concurrent engine subsystems (lock-free buses, parallel ECS shards where multiple threads touch one shared store on disjoint keys/entities), CAP formalizes the exact mental model you want: callers hold per-key or per-slot permissions (`own(h, v)`) that compose via separating conjunction `*` as if disjoint, while the module proves internally that its lock, ticket, or lock-coupling protocol preserves self-stability of those predicates. These bridges are mine, not the paper's.

## Key ideas

- **Fiction of disjointness.** Clients reason about concurrent operations on a shared structure (such as `remove(h, v1) || remove(h, v2)`) using separating conjunction over per-element predicates `in(h, v)` / `out(h, v)` with the axiom `own(h, v) * own(h, v) => false`, even though both threads mutate the same underlying shared region.
- **Shared regions plus action permissions.** Logical state splits into thread-local state and named shared regions `r` equipped with an action protocol `I(r, x)` of state transitions `A : P ~> Q`. Threads hold splittable fractional permissions `[A]_pi^r` (with `pi in (0, 1]`) in their local state authorizing them to perform action `A`; holding full permission `1` guarantees no other thread can perform `A`.
- **Self-stable predicates hide interference.** Unlike RGSep or SAGL, where rely/guarantee interference relations leak into function specifications, a CAP module packages both state and allowed interference inside abstract predicates that are proved *self-stable* under all protocol actions. Clients never see the module's internal regions or actions.
- **Logical repartitioning (`equiv_V`).** The proof system includes a view-shift/repartitioning operator that creates fresh shared regions and transfers resources or permissions between local and shared state without changing concrete memory (for instance, exchanging `Locked(h.lock)` for a sequential `Set` predicate and a return-gap permission `SGap`).
- **Layered verification across implementations.** The paper proves two distinct lock implementations (a CAS spinlock and a Linux-style ticket lock using `INCR`) against the exact same abstract lock spec (`isLock(x)`, `Locked(x)`), then verifies both a coarse-grained locked set and a fine-grained hand-over-hand lock-coupling sorted-list set on top of that abstract lock spec.
- **Soundness via step-indexed configuration safety.** Theorem 4.6 proves soundness (fault-avoiding partial correctness) against a single concrete operational semantics (avoiding two-semantics instrumented proofs) via abstract state locality (Lemma 4.7), which directly validates the parallel composition and frame rules.

## Caveats

CAP establishes fault-avoiding partial correctness (safety), not termination, deadlock-freedom, or liveness. The authors explicitly note that CAP proofs are slightly more verbose in practice than RGSep or SAGL proofs (e.g., for the lock-coupling list) as the price of hiding interference behind module boundaries. Its repartitioning operator `equiv_V` cannot be invoked directly inside a client's abstract module specification to update client auxiliary state (a limitation the authors note relative to Jacobs & Piessens and later addressed by TaDA/Iris). No mechanization or automated verifier is evaluated in this paper.

## Links

- Extended technical report PDF (Cambridge UCAM-CL-TR-777, as read): https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-777.pdf
- Cambridge TR landing page: https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-777.html
- DOI (ECOOP 2010): https://doi.org/10.1007/978-3-642-14107-2_24
- Author publication page (Gardner, Imperial): http://www.doc.ic.ac.uk/~pg/publications/Dinsdale-Young2010Concurrent.html
