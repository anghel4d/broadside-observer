---
title: "Building Correct Systems Software (lease-client: Aeneas-to-Lean proofs, Veil model checking, refinement and deterministic simulation)"
authors:
  - "Marc Brooker"
year: 2026
venue: "Marc's Blog (brooker.co.za), 30 Nov 2026 (concurrency-testing addendum 4 Dec); marcbrooker/lease-client (Apache-2.0)"
arxiv: null
doi: null
source: "https://brooker.co.za/blog/2026/11/30/correctness"
version_reviewed: "web 2026-11-30 with the 4 Dec Shuttle addendum (fetched 2026-12-05)"
topics:
  - "formal-verification"
  - "model-checking"
  - "refinement-proofs"
  - "deterministic-simulation-testing"
  - "mutation-testing"
  - "distributed-locks"
  - "lean"
  - "rust"
  - "agentic-coding"
seed_rank: 2811
seed_batch: "craft-2026-12-05"
reviewed: "2026-12-05"
pool: "systems"
relevance_score: 8
lineage: concurrent-data-structures
cites:
  - title: "Building Correct Systems Software"
    url: "https://brooker.co.za/blog/2026/11/30/correctness"
    year: 2026
    arxiv: null
    doi: null
  - title: "marcbrooker/lease-client (GitHub repository)"
    url: "https://github.com/marcbrooker/lease-client"
    year: 2026
    arxiv: null
    doi: null
  - title: "awslabs/amazon-dynamodb-lock-client (the Java predecessor)"
    url: "https://github.com/awslabs/amazon-dynamodb-lock-client"
    year: null
    arxiv: null
    doi: null
  - title: "Veil"
    url: "https://veil.dev/"
    year: null
    arxiv: null
    doi: null
  - title: "Aeneas (Rust-to-Lean verification toolchain)"
    url: "https://aeneasverif.github.io/projects/"
    year: null
    arxiv: null
    doi: null
  - title: "turmoil (deterministic simulation testing for Rust)"
    url: "https://docs.rs/turmoil/latest/turmoil/"
    year: null
    arxiv: null
    doi: null
  - title: "awslabs/shuttle (randomized concurrency testing for Rust)"
    url: "https://github.com/awslabs/shuttle"
    year: null
    arxiv: null
    doi: null
see:
  - "2793-tla-model-checking-4-600-faster-on-a-gpu-paxoscommit-in-3-65-seconds-warpsp"
  - "1019-formally-verified-lock-free-software-transactional-memory-for-scientific-measurement"
---

# Building Correct Systems Software (lease-client: Aeneas-to-Lean proofs, Veil model checking, refinement and deterministic simulation)

## One-sentence takeaway

Brooker uses a small Rust distributed-lock client (leases on Aurora DSQL or DynamoDB, a rewrite of AWS's Java `amazon-dynamodb-lock-client`) to show a full 2026 correctness stack built mostly by an agent. The stack has a misuse-resistant API, a written spec, a no-IO core crate, Aeneas-extracted Lean proofs of the real code, Veil model checking (10,198,126 states), a Lean refinement proof tying the two together, inductive invariants, turmoil deterministic simulation with a Lean runtime monitor, Shuttle concurrency tests and mutation tests that check the proofs are not vacuous. It cost him "probably three hours of my time, and a day of Kiro's time", and an external check still found two liveness bugs.

## Why it matters here

Anoptic's wait-free buses and arenas, and the lockstep simulation core of GRID COMMAND, are exactly the "low-level components with an awful lot of leverage" this recipe targets. The post is a concrete, priced layering to copy. (1) **Split a no-IO core from the IO shell** so proofs and model checking aim at the protocol and not the plumbing. That is the same split a deterministic sim tick wants. (2) **Use one state predicate three times.** The Lean check that judges each model-checking state also judges every deterministic-simulation state at run time, so the tests can only follow transitions the model allows. (3) **Keep a "what is not covered" list in the README** and let an agent loop push items from untested to tested to model-checked to proven. That loop fits Broadside's own agent workflow. (4) **Treat agent claims about proof scope as suspect.** The external check (Project C2) caught a timing bug in an area the agent said was proven. It sits next to 2793 (fast TLA+ checking on a GPU): together they make "model-check the bus" routine. The mappings to Anoptic and GRID COMMAND are my reading.

## Key ideas

- **API that resists misuse.** `is_valid()` makes the timing assumption explicit ("check before acting, act within max_pause"). A clock-free fenced write (`lease.guard()` → `store.fenced(...)`, returning Applied, Rejected or other outcomes) enforces lock ownership in the store without trusting clocks. The config object rejects invalid settings.
- **The spec comes first.** It has properties (P1 mutual exclusion; P2–P4 fence monotonicity and ownership of fenced or CAS writes; P9 liveness after a holder crash), assumptions (A1 bounded clock drift ρ, A7 lock records never deleted while in use) and the semantics required of DSQL and DynamoDB: linearizable reads and strictly serializable CAS. P1 depends on A1, but the fence-ordering properties do not.
- **Proof and checking layers.** Aeneas translates the safe-Rust core (no `unsafe`, enforced at build) into Lean and proves no-panic and the timing logic. Veil checks a protocol model exhaustively by BFS (2 clients, 3 steps, 3 writes, 10.2 M states). A Lean refinement links the Veil model to the Aeneas model and proves P2–P4. Inductive invariants prove P1 for all sizes, with cvc5 in the trusted base for now.
- **Testing layers.** turmoil deterministic simulation injects failures and timing and forces 15 rare protocol transitions. Shuttle randomly tests the `Send + Sync` client (added 4 Dec). There are also unit and property tests (state-codec round trip) and integration tests against real tables.
- **Non-vacuity.** Mutation testing runs at the proof, model-checking and simulation levels. Other checks: no `sorry` and no new axioms, a deliberately false "witness" property that must fail, and the monitor's definition cross-checked against the proof.

## Caveats

These are the author's claims about his own library. "Lowest bug density" is his judgement, not a measurement, and he says outright that the code is unlikely to be bug-free. The protocol is a lease-based distributed lock over a database, not a shared-memory lock-free structure, so the model-checking and DST layers transfer to Anoptic more directly than the proof layer does. Aeneas targets Rust; Anoptic is C23, so the "prove the real code" step would need a C-side equivalent (my inference). Concurrency coverage is randomized testing, not proof. The model check is bounded, and the trusted base includes Aeneas and cvc5. Kiro and the Project C2 check are referenced, but how they work is not described in detail.

## Links

- Post: https://brooker.co.za/blog/2026/11/30/correctness
- Repository: https://github.com/marcbrooker/lease-client
- README (what is proved, model-checked and tested): https://github.com/marcbrooker/lease-client/blob/main/README.md
- Veil: https://veil.dev/
- Aeneas: https://aeneasverif.github.io/projects/
- turmoil: https://docs.rs/turmoil/latest/turmoil/
- Shuttle: https://github.com/awslabs/shuttle
