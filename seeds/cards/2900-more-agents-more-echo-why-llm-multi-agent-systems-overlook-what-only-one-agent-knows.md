---
title: "More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows"
authors:
  - "Enhao Huang"
  - "Nanjun Zhou"
  - "Yiming Li"
  - "Mengze Hong"
  - "Benying Tan"
  - "Zhan Qin"
  - "Kui Ren"
year: 2026
venue: "arXiv preprint, cs.CL, v1 (PDF stamp 15 Dec 2026; first announced in the Wed 16 Dec 2026 listing); Zhejiang University, Nanyang Technological University, Hong Kong Polytechnic University and Guilin University of Electronic Technology"
arxiv: "2612.24280"
doi: null
source: "https://arxiv.org/abs/2612.24280"
version_reviewed: "arXiv v1 PDF read 2026-12-16: abstract and Figure 1, 1 (introduction, echo, existing remedies), the back-channel description (fingerprint broadcast and selective relay), the main accuracy and token results, 4.6 (mechanism analysis with scripted confederates), the conclusion and the limitations. The appendices, the formal echo model and the per-model tables were skimmed"
topics:
  - "provenance-first-agent-memory"
  - "multi-agent-aggregation"
  - "multi-agent-communication"
  - "evidence-pooling"
  - "truth-discovery"
  - "partial-observability-multiagent"
seed_rank: 2900
seed_batch: "frontier-2026-12-16"
reviewed: "2026-12-16"
pool: "agents"
relevance_score: 7
lineage: agent-memory
cites:
  - title: "Copies or Sources? Measuring How LLM Aggregators Count Restated Evidence in Multi-Agent Systems"
    url: "https://arxiv.org/abs/2610.06192"
    year: 2026
    arxiv: "2610.06192"
    doi: null
  - title: "Integrating Conflicting Data: The Role of Source Dependence"
    url: "https://doi.org/10.14778/1687627.1687690"
    year: 2009
    arxiv: null
    doi: "10.14778/1687627.1687690"
  - title: "The Common Knowledge Effect: Information Sharing and Group Judgment"
    url: "https://doi.org/10.1037/0022-3514.65.5.959"
    year: 1993
    arxiv: null
    doi: "10.1037/0022-3514.65.5.959"
see:
  - "2866-llm-aggregators-count-copies-where-they-should-count-sources"
---

# More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

## One-sentence takeaway

When the facts favouring the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes it worse, because agents spend their messages on what recipients already hold: each shared fact gets one voice per agent while a hidden fact gets one. A back-channel in which agents broadcast 8-byte fingerprints of their holdings and relay only what some recipient lacks lifts Gemma accuracy from 30.0% to 93.8%, and with 17 Gemma agents stays above 91% where the default falls to 10.2%.

## Why it matters here

This is the communication-side version of the provenance problem that 2866 measured on the aggregation side: dependent sources lend a claim support it has not earned. The remedy is also structural rather than a prompt: make holdings visible with cheap fingerprints, then send each fact once. Multi-agent coordination with dispersed information is exactly the shape of RTS and GRID COMMAND team AI under partial observability, where several controllers each see part of the map; the fingerprint idea transfers to any setting where agents exchange state summaries. That bridge is this card's reading. 2866 is listed under `see` as related; the paper cites a same-author-group work titled "Copies or Sources?" (arXiv 2610.06192), which is not the same arXiv id as 2866 (2612.15557).

## Key ideas

- **Echo as self-created source dependence.** Viewed as truth discovery over agents' messages, the hidden-profile trap comes from agents repeating what recipients already have. With Gemma, 87% of what agents convey is already known to its recipient with four agents, and 98% with seventeen.
- **Causal check with confederates.** Adding scripted confederates that repeat shared facts lowers accuracy as their number grows (−11.8 points with seven, p = 0.003); confederates repeating a hidden fact raise it by more than 26 points; length-matched filler changes neither. With relayed KV caches, caches repeating held facts cost 43–54 points.
- **The back-channel.** Every agent broadcasts fingerprints of the units it holds (8 bytes per fact), then relays only units that some recipient lacks, so each fact reaches the decision once. It needs no training and plugs into textual or latent protocols.
- **Results.** Accuracy rises from 30.0% to 93.8% with Gemma, above all ten baselines, and from 20.7% to 96.6% with Qwen3.6-Plus, using fewer tokens. Removing repetition from the transcript recovers about half the gain; the other half needs knowing what recipients hold. The trap and remedy carry over to orchestrator-worker systems, latent communication and real web documents.
- **Rewording.** When every shared fact is reworded so no two agents hold the same text, fingerprints match nothing, but the back-channel still raises Gemma from 28.5% to 71.2%; in the two-agent relay a short list of holdings recovers the full gain.

## Caveats

The back-channel needs units that agents can name; knowledge not held as explicit units must first be written out. The study assumes cooperative agents that report holdings truthfully. Evaluation is decision tasks in English. Fingerprints reveal holdings unless committed fingerprints or private set intersection are used across parties, which the paper only sketches.

## Links

- arXiv: https://arxiv.org/abs/2612.24280
- PDF: https://arxiv.org/pdf/2612.24280
- Code and data: https://github.com/EonHao/AgentEcho
