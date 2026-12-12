---
title: "LLM Aggregators Count Copies Where They Should Count Sources"
authors:
  - "Jianxin Gao"
  - "Tianyi Yu"
  - "Linna Deng"
  - "Runze Li"
  - "Zining Wang"
year: 2026
venue: "arXiv preprint, cs.DB, v1 (the PDF stamp reads 3 Sep 2026; first announced in the Fri 11 Dec 2026 listing); China Agricultural University, Tianjin University of Finance and Economics, Jilin University, Tianjin University of Science and Technology"
arxiv: "2612.15557"
doi: null
source: "https://arxiv.org/abs/2612.15557"
version_reviewed: "arXiv v1 PDF read 2026-12-12: abstract, introduction and the four results, related work (repetition effects, multi-agent dependent agreement, provenance and source-aware pooling), setup and decision rule, Study 1 headline numbers (Tables 5–6 as quoted), Study 2 (declaration arms, Figure 2), Table 4 (restatement count under common agent protocols), limitations, and appendix Tables 8–10. Intermediate sections were read for their numbers rather than in full"
topics:
  - "provenance-first-agent-memory"
  - "multi-agent-aggregation"
  - "agent-failure-localization"
  - "evidence-pooling"
seed_rank: 2866
seed_batch: "frontier-2026-12-12"
reviewed: "2026-12-12"
pool: "agents"
relevance_score: 8
lineage: agent-memory
cites:
  - title: "Improving Factuality and Reasoning in Language Models through Multiagent Debate"
    url: "https://arxiv.org/abs/2305.14325"
    year: 2024
    arxiv: "2305.14325"
    doi: null
  - title: "Provenance Semirings"
    url: "https://doi.org/10.1145/1265530.1265535"
    year: 2007
    arxiv: null
    doi: "10.1145/1265530.1265535"
  - title: "Online Reputation and Polling Systems: Data Incest, Social Learning, and Revealed Preferences"
    url: null
    year: 2014
    arxiv: null
    doi: null
  - title: "A Non-divergent Estimation Algorithm in the Presence of Unknown Correlations"
    url: null
    year: 1997
    arxiv: null
    doi: null
  - title: "On the Resemblance and Containment of Documents"
    url: "https://doi.org/10.1109/SEQUEN.1997.666900"
    year: 1997
    arxiv: null
    doi: "10.1109/SEQUEN.1997.666900"
see:
  - "2865-merge-without-measure-entity-resolution-and-deduplication-in-six-agent-memory-systems"
  - "1541-agent-zero-memory-provenance-aware-long-term-memory-for-llm-agents"
  - "2631-ledger-auditable-agent-memory-under-change"
---

# LLM Aggregators Count Copies Where They Should Count Sources

## One-sentence takeaway

When an LLM pools agent reports, it responds to how many times a reading is restated rather than to how many independent sensors produced it, even when every record names its source. On a synthetic sensing task with an exact Bayesian oracle, two of three models recover only 15–19% of the belief shift that independent sensors should cause. Meanwhile restating one reading 2 to 13 times drives early, unjustified commitment up to about 98%. The fix that works on all three models is structural: state each reading once and point at it afterwards, or say in one sentence that a relay adds no evidence.

## Why it matters here

Broadside's agent designs keep producing exactly the duplication this paper measures. Relays, shared memory, retrieval of near-duplicates, all-to-all debate and summarisers that repeat instead of referring all turn one measurement into many messages. The practical rule is to carry provenance as structure, not as labels. Deduplicate at the source before the aggregator sees the transcript, and log a restatement count per reading, which the paper notes can be computed without calling a model. This is the read-side partner of 2865, which audits the write-side identity decisions memory stores make without error rates. Together with 1541 and 2631 it argues that provenance has to be enforced by the system rather than trusted to the model. These bridges are this card's reading; the paper cites neither 2865 nor the other library cards.

## Key ideas

- **Task and oracle.** The generative process is fully specified, so an exact Bayesian posterior fixes both the right belief and the right action. The aggregator either commits (+1 if right, −1 if wrong) or pays cost c for one more sensor of reliability r. Each item is rendered as a family of transcripts that hold the evidence and the correct action fixed and vary one thing: length, format, speakers, record count, restatement count, or one declaration sentence. The model is never asked to count sources. Models: DeepSeek V4 Flash, Gemini 3.5 Flash-Lite, GPT-5.6 Luna; 1,000 matched items per condition, cluster bootstrap, Holm-corrected sign tests.
- **Source labels barely register.** Swapping one shared sensor for k independent ones should move belief by 1.55 log-odds. On source-labelled transcripts DeepSeek moves 0.236 (15.2% recovered) and Gemini 0.291 (18.8%). On pre-merged transcripts, where each sensor contributes exactly one canonical record, they recover 95.0% and 85.5%. Belief implies the correct QUERY on only 30.8% and 31.6% of one-sensor traces, against the correct COMMIT on 83.9% and 90.8% of independent-sensor traces that look the same on the page.
- **Restatement is a dose.** Early commitment per 1,000 items (DeepSeek / Gemini / Luna) rises from 438 / 561 / 267 at two restatements to 982 / 981 / 711 at thirteen. Packing 8 copies into one record gives 851 / 918 / 593. Token-matched padding, prose instead of records, and value-free references ("see report 1") all stay at 0/1000. Speaker identity shifts the level but is neither necessary nor sufficient.
- **A declaration works through its content.** One sentence saying what a relay is (it adds no evidence) cuts shared-root early commitment from 517 / 568 / 289 to 62 / 0 / 0 and keeps independent-root correct commitment high (848 / 969 / 987). A same-length placebo sentence that truthfully describes the record format makes things worse: 603 / 809 / 499. An explicit counting rule on top of the declaration still helps DeepSeek (67 → 11 per 1,000).
- **Protocol map (Table 4).** The paper writes restatement count per protocol: relay chain of depth d → d; broadcast or shared memory with w copies → w; retrieval with δ near-duplicates → δ; all-to-all debate with n agents over R rounds → O(nR); a summariser that repeats → k, one that refers → 1; merge before decision → 1. The authors place it next to known results: data incest in distributed estimation, covariance intersection for unknown correlation, and provenance semirings separating alternative from joint derivation.

## Caveats

The task is small and synthetic by design, and the correct action sits near an information-acquisition boundary, so the rates are a stress test, not an estimate of deployment loss; the authors name a real retrieval pipeline as the next step. The three models are cost-efficient worker/router tiers, and whether larger reasoning models track sources better is untested. Each declaration is one fixed sentence, so content and wording are confounded. Numbers are model-stated probabilities turned into actions by a decision rule, and Section 5.3 notes that directly elicited actions do not always follow them. The arXiv stamp (3 Sep) predates the 11 Dec announcement. No code or data URL was found in the PDF.

## Links

- arXiv: https://arxiv.org/abs/2612.15557
- PDF: https://arxiv.org/pdf/2612.15557
