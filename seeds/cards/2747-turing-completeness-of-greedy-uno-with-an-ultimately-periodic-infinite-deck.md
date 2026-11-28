---
title: "Turing Completeness of Greedy UNO with an Ultimately Periodic Infinite Deck"
authors:
  - "T. V. Kuptsov"
  - "G. A. Khaziev"
year: 2026
venue: "arXiv preprint (cs.CC)"
arxiv: "2611.29739"
doi: null
source: "https://arxiv.org/abs/2611.29739"
version_reviewed: "v1"
topics:
  - "computational-universality"
  - "games-complexity"
  - "minsky-machines"
  - "vector-addition-systems"
  - "card-games"
seed_rank: 2747
seed_batch: "curiosity-2026-11-29"
reviewed: "2026-11-28"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Turing Completeness of Greedy UNO with an Ultimately Periodic Infinite Deck"
    url: "https://arxiv.org/abs/2611.29739"
    year: 2026
    arxiv: "2611.29739"
    doi: null
see: []
---

# Turing Completeness of Greedy UNO with an Ultimately Periodic Infinite Deck

## One-sentence takeaway

A two-player UNO round with a greedy "play the least compatible card" policy and an infinite draw pile uw^ω (a fixed 17-card prefix and a period quadratic in program size) simulates any two-counter Minsky machine. Greedy termination is therefore Σ⁰₁-complete. Under the official voluntary-draw rules, though, the existence of a finite play is decidable through VASS reachability.

## Why it's lovely

The construction uses only colour-or-symbol matching, Skip and Draw Two, with no Wilds or Reverses. Hand multiplicities of a few card types are the counters, and the repeating draw pile is a read-only program tape. The authors stress that the deck has a finite description, so the model is a finite input with an unbounded supply of cards, not a physical deck. What turns the game universal is a single rule. When play is mandatory, a forced draw reveals that a card type is absent, which gives a zero-test. When you may always draw voluntarily, a draw certifies nothing, the zero-test disappears, and the game falls back to decidable vector-addition-system reachability. That is a sharp lesson for anyone designing rule systems. In an RTS trigger language, or in standing rules like ano's する/なる, whether a rule can observe absence ("no unit of type X") is exactly the line between analyzable and Turing-complete. That bridge is my reading, not the paper's.

## Key ideas

- **Theorem 3.1.** There is a fixed u ∈ Γ¹⁷ and a computable map from machines M to periods w_M such that greedy play on uw_M^ω terminates iff M halts. Every available hand play has a unique card type.
- **Corollaries 3.2 and 3.3.** Greedy termination and victory by a designated player are Σ⁰₁-complete, and so is winning-strategy existence under forced-play rules without tie-breaking.
- **Theorem 9.4.** Under unrestricted legal play (draw allowed even with a playable card), the existence of a finite play reduces to reachability in fixed-dimension VASS, so it is decidable and primitive recursive.
- **Proposition 8.2.** No total computable function bounds the maximal duration of a finite greedy play in terms of input length, a busy-beaver phenomenon.
- **Context.** Earlier work showed finite UNO models are NP-complete for one player (Demaine et al.), and Magic: The Gathering and Yu-Gi-Oh! have universality results, but they rely on much richer card effects.

## Caveats

The infinite periodic deck is a modelling choice, and the paper makes no claim about optimal play in ordinary finite-deck UNO. This is a v1 preprint, unrefereed. The authors used ChatGPT (GPT-6 Sol) for editing, proof auditing, translation, VASS discussion and auxiliary verification scripts, and Claude (Opus 5.5) for comparative review, and say they verified everything themselves. I read the introduction, the model, the main theorem and the statements in Sections 8–9, not the full gadget verification.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.29739
- PDF: https://arxiv.org/pdf/2611.29739
