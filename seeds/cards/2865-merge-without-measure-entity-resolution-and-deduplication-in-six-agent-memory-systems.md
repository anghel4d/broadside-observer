---
title: "Merge Without Measure: Entity Resolution and Deduplication in Six Agent-Memory Systems"
authors:
  - "Edward Izgorodin"
  - "Olga Timoshina"
year: 2026
venue: "arXiv preprint, cs.DB, v1 (the PDF stamp and the abs page read 2 Sep 2026; first announced in the Fri 11 Dec 2026 listing); Mnemoverse.AI, Funchal, Madeira"
arxiv: "2612.15556"
doi: null
source: "https://arxiv.org/abs/2612.15556"
version_reviewed: "arXiv v1 PDF read 2026-12-12: abstract, introduction and four contributions, the pinned-version footnote, the record-linkage background (blocking, Fellegi–Sunter, Broder/MinHash, Swoosh), method and scope, the Merge Accountability Criteria with Table 3 and its footnotes, 5.1 (the authors' own system), and the LongMemEval knowledge-update experiment as summarised in the introduction. The per-system sections were read as summarised in the introduction and Table 3, not line by line; the falsifiable challenge (Section 10) was read only as stated in the abstract"
topics:
  - "provenance-first-agent-memory"
  - "agent-memory"
  - "entity-resolution"
  - "record-linkage"
  - "benchmark-validity"
seed_rank: 2865
seed_batch: "frontier-2026-12-12"
reviewed: "2026-12-12"
pool: "agents"
relevance_score: 8
lineage: agent-memory
cites:
  - title: "A Theory for Record Linkage"
    url: "https://doi.org/10.1080/01621459.1969.10501049"
    year: 1969
    arxiv: null
    doi: "10.1080/01621459.1969.10501049"
  - title: "On the Resemblance and Containment of Documents"
    url: "https://doi.org/10.1109/SEQUEN.1997.666900"
    year: 1997
    arxiv: null
    doi: "10.1109/SEQUEN.1997.666900"
  - title: "Swoosh: A Generic Approach to Entity Resolution"
    url: null
    year: 2009
    arxiv: null
    doi: null
  - title: "LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory"
    url: "https://arxiv.org/abs/2410.10813"
    year: 2025
    arxiv: "2410.10813"
    doi: null
  - title: "MemGPT: Towards LLMs as Operating Systems"
    url: "https://arxiv.org/abs/2310.08560"
    year: 2023
    arxiv: "2310.08560"
    doi: null
  - title: "From Local to Global: A Graph RAG Approach to Query-Focused Summarization"
    url: "https://arxiv.org/abs/2404.16130"
    year: 2024
    arxiv: "2404.16130"
    doi: null
see:
  - "004-memgpt-towards-llms-as-operating-systems"
  - "074-from-local-to-global-a-graph-rag-approach-to-query-focused-s"
  - "2631-ledger-auditable-agent-memory-under-change"
  - "2632-stalebench-isolating-stale-retrieval-in-agent-memory-and-pricing-the-fix"
  - "2819-the-bitter-lesson-for-agent-memory"
  - "1541-agent-zero-memory-provenance-aware-long-term-memory-for-llm-agents"
---

# Merge Without Measure: Entity Resolution and Deduplication in Six Agent-Memory Systems

## One-sentence takeaway

A dated source-code review of six shipping agent-memory systems (Mem0, Graphiti/Zep, Letta and letta-code, GraphRAG, Cognee, LangMem) at pinned commits finds that their write-time "is this the same entity or fact?" decisions use hardcoded constants or unscored LLM calls. None publishes a false-merge rate, none derives its threshold from an error budget, and none records which two entries it fused, so no merge can be undone. On the paper's three Merge Accountability Criteria, 15 of 16 applicable cells are negative and one is partial. The same review shows LongMemEval's knowledge-update grader cannot tell "store both and rank the newer first" from real invalidation.

## Why it matters here

This is the record-linkage audit for Broadside's `provenance-first-agent-memory` thread. The MAC rubric is a cheap design checklist for any memory Broadside builds. (1) State an error rate for the identity decision. (2) Keep a merge record that can reconstruct and undo the fusion, which an append-only log or git history makes almost free. (3) Derive thresholds from a stated error budget. It sits next to LEDGER (2631, explicit rules decide what is current), StaleBench (2632, metrics that rank memory policies backwards) and 2819 (an immutable event log plus search beats memory pipelines). The common message is to bind identity late and keep the history. The LongMemEval finding is a warning about treating that benchmark's knowledge-update score as evidence that a memory invalidates correctly. These bridges are this card's reading; the paper itself cites MemGPT (004) and GraphRAG (074), not 2631, 2632, 2819 or 1541.

## Key ideas

- **What the six systems do at pinned commits (Aug 2026).** Graphiti runs a deterministic resolution ladder (3-gram shingles, MinHash, LSH banding gated at Jaccard 0.9, candidate floor cosine 0.6 over top-15) that ends in an LLM. Mem0 links entities at cosine 0.95 but never merges memories (top-10 window). GraphRAG matches entities by exact uppercased string equality at index time. Cognee's entity identity is a uuid5 hash of the lowercased name (difflib 0.8 opt-in). Letta's write path has no contradiction check: agent string edits plus, in letta-code, a default-on reflection subagent. LangMem's put is a blind overwrite; its store manager lets an LLM choose insert/update/delete over a top-5 window. Mem0 and Cognee make no conflict decision at all.
- **The old stack, without its accountability.** The candidate windows are blocking; the thresholds descend from Newcombe and Fellegi–Sunter; Graphiti's pipeline is Broder's near-duplicate stack. What did not carry over: Fellegi–Sunter require the operator to set the false-link and false-non-link rates first and derive the cutoffs from them. Dunn's 1946 design kept an index rather than merging. Swoosh names the property that licenses a destructive merge. The systems' own papers cite no entity-resolution or record-linkage literature.
- **Asymmetric errors under early binding.** A false split leaves redundancy. A false merge contaminates every fact attached to the surviving entity and blocks later correct merges. In batch settings, deferred re-clustering beat baseline linkage by 15–27% F-measure; the authors note that streaming agent memory lacks those batch, schema'd conditions.
- **Merge Accountability Criteria.** MAC-1: a stated false-merge or false-split rate at the operating threshold. MAC-2: a merge record that can reconstruct and undo the fusion. MAC-3: a threshold derived from a stipulated error budget. Of 16 applicable cells across the six systems, 15 are No and one is Partial: letta-code keeps every state in git but records no merge decision ("a history with nothing to point at"). The legacy Letta server ships BlockHistory undo/redo, but nothing outside tests calls the checkpoint writer. Wikidata is printed as a reference row that passes MAC-2. The authors' own system, Mnemoverse, is scored on the same rubric and passes none.
- **LongMemEval knowledge-update subset (78 of 500 questions).** The grading prompt accepts an answer that carries the superseded value alongside the new one. In a paired run of the benchmark's own grader (the only execution in the paper; no memory system was run), "store both, rank newer first" scores 78.2% against 80.8% for invalidation-as-deletion (p = 0.83). The tie is a cancellation: deletion wins the current-value stratum 11:0 (p = 0.0010) and loses the lookback stratum 1:10 (p = 0.0117).

## Caveats

The authors build a competing memory product (Mnemoverse). They score it on their own rubric and print its row, but the conflict of interest stands. The review reads code, documentation and maintainer threads at specific commits. No reviewed system was executed, so the paper shows missing accountability artifacts, not measured false-merge rates. These systems move fast, and every claim is scoped to the pinned versions and retrieval dates (around 1–25 Aug 2026). The MAC criteria are the authors' own synthesis from record-linkage practice. The LongMemEval experiment exercises only the reader-grader pair, on 78 questions. The arXiv stamp (2 Sep) predates the 11 Dec announcement. This card did not read the per-system sections line by line.

## Links

- arXiv: https://arxiv.org/abs/2612.15556
- PDF: https://arxiv.org/pdf/2612.15556
