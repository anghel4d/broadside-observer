---
title: "New Hash Functions and Their Use in Authentication and Set Equality"
authors:
  - "Mark N. Wegman"
  - "J. Lawrence Carter"
year: 1981
venue: "Journal of Computer and System Sciences 22(3), pp. 265–279"
arxiv: null
doi: "10.1016/0022-0000(81)90033-7"
source: "https://archive.org/details/wegman-m.-n.-carter-j.-l.-1981.-new-hash-functions-and-their-use-in-authenticati"
version_reviewed: "Published JCSS article scan (15 pages, pp. 265–279) from the Internet Archive, read in full: strongly universal_n definitions, authentication tags, the small almost-strongly-universal class, multi-message keys, set-equality tester, and implementation of strongly universal sets"
topics:
  - "universal-hashing"
  - "message-authentication"
  - "set-equality"
  - "incremental-hashing"
  - "randomized-algorithms"
  - "state-hashing"
seed_rank: 3001
seed_batch: "archive-2026-12-30"
reviewed: "2026-12-30"
pool: "systems"
relevance_score: 8
lineage: algorithms-and-complexity
cites:
  - title: "Universal Classes of Hash Functions"
    url: "https://doi.org/10.1016/0022-0000(79)90044-8"
    year: 1979
    arxiv: null
    doi: "10.1016/0022-0000(79)90044-8"
  - title: "New Directions in Cryptography"
    url: "https://doi.org/10.1109/TIT.1976.1055638"
    year: 1976
    arxiv: null
    doi: "10.1109/TIT.1976.1055638"
  - title: "Extendible Hashing—A Fast Access Method for Dynamic Files"
    url: "https://doi.org/10.1145/320083.320092"
    year: 1979
    arxiv: null
    doi: "10.1145/320083.320092"
  - title: "Codes Which Detect Deception"
    url: "https://doi.org/10.1002/j.1538-7305.1974.tb02751.x"
    year: 1974
    arxiv: null
    doi: "10.1002/j.1538-7305.1974.tb02751.x"
see:
  - "781-new-directions-in-cryptography"
---

# New Hash Functions and Their Use in Authentication and Set Equality

## One-sentence takeaway

Wegman and Carter define *strongly universal* hash families and show two uses: authentication tags that even a computationally unbounded attacker cannot forge (the root of Wegman–Carter MACs), and a set-equality tester that keeps a group-valued hash "abbreviation" per set, updated in O(1) on add and delete.

## Why it matters here

The set-equality tester is exactly the incrementally maintained state hash that a deterministic lockstep RTS like GRID COMMAND needs for desync detection. XOR (or add) a keyed hash of each entity or component into a running digest as it changes, then compare digests across peers. The paper also bounds the false-equal probability for *any* input, not just random inputs, which is the guarantee that matters when the input is adversarial or highly structured. The same idea covers cheap snapshot/version identity in `ano` and replay hashes in Broadside tooling. Those bridges are mine.

## Key ideas

- **Strongly universal_n.** A family `H: A → B` is strongly universal_n if, for any `n` distinct inputs and any `n` outputs, exactly `|H|/|B|^n` functions map those inputs to those outputs. Polynomials of degree below `n` over a finite field form such a family.
- **Small almost-strongly-universal class.** Split the message into blocks and hash each with a function from a strongly universal_2 class that halves its length. Concatenate and repeat with fresh functions (a sequence of about `log₂ a′ − log₂ b′` of them for `a′`-bit messages and `b′`-bit tags) until one block remains. Choosing a function then needs `O((m + log log n) · log n)` key bits instead of `O(n)`.
- **Provably secure authentication.** Sender and receiver share a secret hash function, and the tag is the message's hash. Security holds against an enemy with unlimited computing power, unlike public-key signatures, which the paper notes can always be broken by exhaustive search. A refinement reuses one long key across many messages, each needing an extra short key, and asymptotically meets the total-key-length lower bound.
- **Set-equality tester.** Each set name carries an abbreviation `V` in a group `G` (for example bit strings under XOR). ADD does `V := V ⊕ h(x)`, DELETE applies `h(x)⁻¹`, and TEST compares abbreviations. DIFF is `V_i ⊕ V_j` under XOR. A hash table indexes sets by abbreviation for FIND.
- **One-sided error with a bound.** "Unequal" is always correct. Section 6 builds a strongly universal `h` lazily, giving each new element a fresh random group value stored in an associative memory, and proves that a TEST then wrongly says "equal" with probability at most `1/|G|`.

## Caveats

- **Key handling.** The authentication guarantee needs a secret key per message (or the paper's multi-message refinement). Modern MACs replace the one-time pad part with a cipher or PRF, which changes the security argument.
- **Lazy random table vs. fixed functions.** The set-equality proof uses truly random per-element values held in a table. A fixed fast hash (such as xxHash) in a game engine has no such guarantee, so treat the paper's bound as the ideal, not what you actually get.
- **Restricted operations.** ADD needs the element absent and DELETE needs it present. DIFF needs every element to be its own inverse (e.g. XOR). Multiset or ordered-state hashing needs other group choices.

## Links

- PDF (JCSS article scan, Internet Archive item, as read): https://archive.org/details/wegman-m.-n.-carter-j.-l.-1981.-new-hash-functions-and-their-use-in-authenticati
- DOI (Journal of Computer and System Sciences): https://doi.org/10.1016/0022-0000(81)90033-7
