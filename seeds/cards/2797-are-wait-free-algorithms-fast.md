---
title: "Are Wait-Free Algorithms Fast?"
authors:
  - "Hagit Attiya"
  - "Nancy Lynch"
  - "Nir Shavit"
year: 1994
venue: "Journal of the ACM 41(4), 725–763, July 1994 (earlier technical memo MIT/LCS/TM-442, March 1991)"
arxiv: null
doi: "10.1145/179812.179902"
source: "https://groups.csail.mit.edu/tds/papers/Lynch/jacm94-waitfree.pdf"
version_reviewed: "JACM 1994 scan from the MIT theory group site (OCR text, noisy in places); read the abstract, introduction, problem definitions, algorithm outlines, lower-bound statement and discussion; the lemma-level proofs were skimmed, not checked"
topics:
  - "wait-free"
  - "time-complexity"
  - "approximate-agreement"
  - "lower-bounds"
  - "atomic-registers"
  - "fault-tolerance-cost"
seed_rank: 2797
seed_batch: "archive-2026-12-04"
reviewed: "2026-12-04"
pool: "engines"
relevance_score: 7
lineage: concurrent-data-structures
cites:
  - title: "Wait-free synchronization"
    url: "https://doi.org/10.1145/114005.102808"
    year: 1991
    arxiv: null
    doi: "10.1145/114005.102808"
see:
  - "036-wait-free-synchronization"
  - "1653-wait-free-locks-should-not-fear-later-arrivals"
  - "031-michael-scott-lock-free-queue"
---

# Are Wait-Free Algorithms Fast?

## One-sentence takeaway

For approximate agreement on single-writer multi-reader atomic registers, the paper proves that every wait-free algorithm needs at least log n time even when nothing fails and all processes run at about the same speed, while a non-wait-free algorithm does it in constant time, which is a provable Ω(log n) price for crash-tolerance in the failure-free case. Matching it, the authors give an O(log n) wait-free algorithm, built from a constant-time two-process algorithm and an integrated fast/slow construction.

## Why it matters here

Wait-free buses are one of Anoptic's design commitments. This paper is the early, careful counterweight to the assumption that wait-free automatically means fast: it separates the guarantee (every non-faulty process finishes) from the normal-case cost, and shows the two can diverge by a log factor for a specific problem and primitive. It reads as a theoretical companion to the Herlihy wait-free hierarchy card (036). It suggests asking, per bus, what the failure-free latency actually is and whether stronger primitives (the authors note read-modify-write registers would give a constant-time wait-free algorithm for this problem) change the answer, which is a question for real hardware with fetch-and-add or CAS. The bridge to Anoptic buses is my reading. The result concerns approximate agreement, not queues.

## Key ideas

- **Measuring the cost of the guarantee.** Compare algorithms only in "normal" failure-free executions, using the Lamport-style time measure for asynchronous algorithms. Wait-free algorithms must terminate even if others crash, so the comparison is only fair where both terminate.
- **The problem and model.** Each process starts with a real input, and outputs must be within ε of each other and within the input range. The model is single-writer multi-reader atomic registers. The task is a weaker variant of consensus, related to clock synchronization.
- **Three results.** (1) A two-process wait-free algorithm with constant time independent of input range and ε, by having the two processes decide on information that is approximately but not exactly the same, with no waiting. (2) An n-process wait-free algorithm in O(log n) time, from a fast wait-free input collection plus a combination of wait-free (slow but safe) and non-wait-free (fast) algorithms. (3) A matching lower bound of log n, attained in synchronous executions, hence an Ω(log n) time separation from the non-wait-free model.
- **Work/time trade-off.** The constant-time two-process algorithm behaves badly if one process fails. Any wait-free algorithm with good normal-case time for two processes has some execution where the work depends non-trivially on ε and the input range.
- **Where it stops.** The authors state the open question as whether wait-free computation can always be had for no more than a logarithmic slowdown, and note first steps in the randomized setting.

## Caveats

The result is specific to approximate agreement on single-writer atomic registers. They explicitly say that with powerful read-modify-write registers a constant-time wait-free algorithm exists, so the lower bound does not transfer to CAS or fetch-and-add hardware, nor to wait-free queues and buses built on them. It does not measure cache or contention effects. The lower bound is in a stylized step-count time model. I did not check the lemma-level proofs, and the PDF is an OCR scan with garbled symbols in places. The Anoptic bridge is my reading.

## Links

- DOI: https://doi.org/10.1145/179812.179902
- PDF (MIT theory group, JACM version, as read): https://groups.csail.mit.edu/tds/papers/Lynch/jacm94-waitfree.pdf
- Technical memo version (MIT-LCS-TM-442, 1991): https://hdl.handle.net/1721.1/149170
