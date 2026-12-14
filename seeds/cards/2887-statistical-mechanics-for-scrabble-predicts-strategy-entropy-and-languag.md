---
title: "Statistical mechanics for Scrabble predicts strategy, entropy and language"
authors:
  - "Olivier Witteveen"
  - "Marianne Bauer"
year: 2026
venue: "arXiv preprint (physics.bio-ph), v2 11 Dec 2026"
arxiv: "2605.00813"
doi: null
source: "https://arxiv.org/abs/2605.00813"
version_reviewed: "v2 (11 Dec 2026): abstract, significance statement, introduction, rules section, model-fit figure captions, acknowledgements"
topics:
  - "maximum-entropy"
  - "statistical-physics"
  - "board-games"
  - "player-modelling"
  - "game-ai-fingerprints"
seed_rank: 2887
seed_batch: "curiosity-2026-12-15"
reviewed: "2026-12-14"
pool: "game-ai"
relevance_score: 7
cites:
  - title: "Quackle (open-source Scrabble AI)"
    url: "https://github.com/quackle/quackle"
    year: 2006
    arxiv: null
    doi: null
  - title: "cross-tables.com tournament Scrabble records"
    url: "https://www.cross-tables.com/"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2872-seeded-random-number-streams-as-fingerprints-screening-published-data"
---

# Statistical mechanics for Scrabble predicts strategy, entropy and language

## One-sentence takeaway

Strip the letters off finished Scrabble boards and treat the 93–99 occupied squares as a connected graph on the lattice. A pairwise maximum-entropy model fitted to tournament games then reproduces word-length statistics and board geometry, and its parameters read out strategy. The bare tile pattern is enough to tell which language was played, and whether a human or the Quackle AI played it.

## Why it's lovely

It is the Ising-model playbook (the tool that famously describes neural spike trains and bird flocks) pointed at a board game. The fitted couplings are readable as play: diagonally adjacent squares couple negatively, as word placement predicts, and the 50-point "bingo" bonus shows up as extra seven- and eight-letter words. The physics surprise is that entropy does not grow with dictionary size, as crossword theory predicts. It tracks how players play, because many short words over many turns make messier, higher-entropy boards. Quackle's self-play boards are measurably lower entropy than human ones.

For Broadside's game-AI side this is a cheap, interpretable "style fingerprint" from end states alone. The same max-ent pairwise fit could separate bot from human, or one AI personality from another, using replays of final map control in GRID COMMAND, without features engineered by hand. That bridge is mine. It pairs with 2872, where a generator's output is recognizable from its statistics.

## Key ideas

- **Data.** Final boards from human tournament games (cross-tables.com), plus 50,000 Quackle self-play games in five languages.
- **Model.** The least-structured distribution over connected tile graphs that matches observed means and pairwise covariances, adapted from max-ent methods to graphs that must be connected.
- **Predictions out of sample.** Word counts, word-length distributions (including the bingo bump) and perimeter-to-area ratios, from snake-like to compact boards.
- **Inference.** Entropy differences and distinguishability across languages without letters. Language assignment from the pairwise model with no explicit feature selection. Human versus AI separation.

## Caveats

- It is v2 of a May 2026 paper (first posted 2605), recency-flexible for this slot, and not new work.
- The language comparison uses Quackle self-play, not human games in every language, so "language" partly means "Quackle's lexicon and move generator in that language".
- Pairwise max-ent is a descriptive model. It says which statistics suffice, not why players choose them.

## Links

- arXiv: https://arxiv.org/abs/2605.00813
- PDF: https://arxiv.org/pdf/2605.00813
- Quackle: https://github.com/quackle/quackle
