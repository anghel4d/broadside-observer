---
title: "Non-blocking Binary Search Trees"
authors:
  - "Faith Ellen"
  - "Panagiota Fatourou"
  - "Eric Ruppert"
  - "Franck van Breugel"
year: 2010
venue: "Proceedings of the 29th ACM SIGACT-SIGOPS Symposium on Principles of Distributed Computing (PODC '10), pp. 131–140; full version York University Technical Report CSE-2010-04 (May 2010)"
arxiv: null
doi: "10.1145/1835698.1835736"
source: "https://www.eecs.yorku.ca/research/techreports/2010/CSE-2010-04.pdf"
version_reviewed: "York University technical report CSE-2010-04 (37 pages), read for the introduction, related work (lock-based BSTs, Barnes's cooperative technique, Valois, Fraser's multi-word-CAS tree, universal constructions, STM), the implementation overview (leaf-oriented tree, flag/mark state field, Info records, the seven CAS step types), the detailed implementation and pseudocode, the structure of the correctness proof (no ABA on update fields, at most one successful child CAS per Info record, non-blocking argument) and future work; the lemma-by-lemma proofs were skimmed, not checked. The PODC proceedings version was not read"
topics:
  - "lock-free"
  - "non-blocking-data-structures"
  - "binary-search-tree"
  - "compare-and-swap"
  - "helping"
  - "linearizability"
  - "concurrent-dictionary"
seed_rank: 2893
seed_batch: "archive-2026-12-16"
reviewed: "2026-12-16"
pool: "systems"
relevance_score: 9
lineage: concurrent-data-structures
cites:
  - title: "A Pragmatic Implementation of Non-blocking Linked-lists"
    url: "https://doi.org/10.1007/3-540-45414-4_21"
    year: 2001
    arxiv: null
    doi: "10.1007/3-540-45414-4_21"
  - title: "Lock-free linked lists and skip lists"
    url: "https://doi.org/10.1145/1011767.1011776"
    year: 2004
    arxiv: null
    doi: "10.1145/1011767.1011776"
  - title: "A method for implementing lock-free shared-data structures"
    url: "https://doi.org/10.1145/165231.165265"
    year: 1993
    arxiv: null
    doi: "10.1145/165231.165265"
  - title: "Concurrent programming without locks"
    url: "https://doi.org/10.1145/1233307.1233309"
    year: 2007
    arxiv: null
    doi: "10.1145/1233307.1233309"
  - title: "Practical lock-freedom (PhD thesis, University of Cambridge)"
    url: "https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-579.html"
    year: 2003
    arxiv: null
    doi: null
  - title: "Hazard pointers: safe memory reclamation for lock-free objects"
    url: "https://doi.org/10.1109/TPDS.2004.8"
    year: 2004
    arxiv: null
    doi: "10.1109/TPDS.2004.8"
  - title: "Wait-free synchronization"
    url: "https://doi.org/10.1145/114005.102808"
    year: 1991
    arxiv: null
    doi: "10.1145/114005.102808"
  - title: "A dichromatic framework for balanced trees"
    url: "https://doi.org/10.1109/SFCS.1978.3"
    year: 1978
    arxiv: null
    doi: "10.1109/SFCS.1978.3"
  - title: "Concurrent manipulation of binary search trees"
    url: "https://doi.org/10.1145/320613.320619"
    year: 1980
    arxiv: null
    doi: "10.1145/320613.320619"
  - title: "The Art of Multiprocessor Programming"
    url: null
    year: 2008
    arxiv: null
    doi: null
see:
  - "298-a-pragmatic-implementation-of-non-blocking-linked-lists"
  - "1630-concurrent-programming-without-locks"
  - "293-epoch-based-reclamation-practical-lock-freedom"
  - "024-hazard-pointers-safe-memory-reclamation-for-lock-free-object"
  - "036-wait-free-synchronization"
  - "765-a-dichromatic-framework-for-balanced-trees"
  - "124-the-art-of-multiprocessor-programming"
---

# Non-blocking Binary Search Trees

## One-sentence takeaway

The first complete lock-free, linearizable binary search tree built only from reads, writes and single-word CAS: keep all keys in the leaves of a leaf-oriented tree so every update changes exactly one child pointer, guard that pointer with a per-node state word (Clean / IFlag / DFlag / Mark) that also points to an Info record describing the pending update, and let any thread that bumps into a flag finish the other thread's operation before retrying its own; Finds only read and never help.

## Why it matters here

In my reading this is the root of the modern lock-free search-tree line (the library already has the list side in Harris 298 and the reclamation side in 024/293; the tree side was missing). For Anoptic and GRID COMMAND the useful part is the shape of the protocol rather than the unbalanced tree itself: an ordered map that worker threads can update concurrently (spatial or priority indexes, job tables keyed by time or id) where updates to different subtrees never touch the same word and readers never write. The "flag = a lock that carries its own key under the doormat" pattern (an Info record anyone can complete) is a reusable recipe for turning a small lock-based critical section over one or two nodes into a non-blocking one, which is more broadly applicable than this particular tree. These bridges are mine, not the paper's.

## Key ideas

- **Leaf-oriented tree.** Internal nodes only route; every key lives in a leaf and every internal node has two children. Insert replaces a leaf by a three-node subtree; Delete splices out a leaf and its parent by swinging the grandparent's child pointer to the sibling. Either way exactly one child pointer near the bottom changes.
- **One state word per internal node.** A CAS-able `update` field packs a state (Clean, IFlag, DFlag, Mark) with a pointer to an Info record (two low pointer bits hold the state on word-aligned machines). A node must be flagged before its child pointer may change; a marked node's children can never change again. This fixes the two lost-update races that a bare child-pointer CAS allows (two adjacent deletes; a delete racing an insert below it).
- **Insert = 3 CAS, Delete = 4 CAS.** Insert: iflag the parent, ichild to swing the pointer, iunflag. Delete: dflag the grandparent, mark the parent, dchild, dunflag. If the mark CAS fails (for example a concurrent insert replaced the leaf), a backtrack CAS removes the DFlag and the delete restarts.
- **Helping.** The Info record holds everything needed to finish the operation, so a thread that finds a flagged or marked node completes that update first, then retries its own. Once an Insert's iflag (or a Delete's dflag and mark) succeeds, nothing can stop it from completing.
- **Correctness structure.** No value is ever stored twice in the same `update` field (no ABA: a backtrack leaves the old Info pointer in place so the word differs from any earlier value), each CAS step of an Info record succeeds at most once and in order, and successful updates linearize at their child CAS. The tree is always a full BST with distinct leaf keys.
- **Concurrency profile.** Updates on different parts of the tree do not interfere; Finds walk root to leaf with plain reads. Compared with lock-based trees that lock along a root-to-leaf path, an update here "locks" at most two nodes next to the leaf.

## Caveats

The tree is unbalanced: the paper gives no rebalancing, so worst-case depth is linear and the good case relies on random insertion order. The technical report assumes fresh memory for every node and Info record and only sketches reclamation (hazard pointers or other schemes, with an extra CAS after unflag/backtrack); a C/C++/Zig port needs a real scheme (024, 293). There is no performance evaluation in the report (the authors list theoretical analysis and experiments as future work), so any speed claim has to come from later benchmarks, not from this paper. Lock-freedom is not wait-freedom: an individual operation can retry indefinitely under contention. The long proof was skimmed for structure, not verified.

## Links

- Full technical report PDF (York CSE-2010-04, as read): https://www.eecs.yorku.ca/research/techreports/2010/CSE-2010-04.pdf
- DOI (PODC 2010): https://doi.org/10.1145/1835698.1835736
- Bibliographic page (Fatourou, FORTH): https://users.ics.forth.gr/~faturu/papers/PODC2010BST.htm
