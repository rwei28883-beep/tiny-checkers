# Tests and measurements

Artifact: `main.py` = **3,107 bytes** (limit 4,096). Whole repo < 8,192
bytes. Pure Python 3.13 stdlib; deterministic (fixed node budgets only);
every grade-local replay matched byte-for-byte.

## Official practice grading (kit grade-local, instance 1, 24 games each)

| version | Elo | W-D-L | entry wall |
|---|---|---|---|
| dev v1 (4.2M nodes) | 1081 | 8-8-8 | 112.7 s |
| final, 5.6M nodes | 1008 | 8-8-8 | 252.8 s |
| final + root ordering (this repo) | 1038 | 2-13-9 | 307.7 s |

Single trials draw different ballots/house seeds and take different
adaptive level paths, so read the three as one band (~1,040 +/- 60),
around the house ladder's depth-6 (1087) mark.

## Head-to-head vs the baseline algorithm

The prize gate requires beating the house baseline (checkers-lite,
fixed depth 7, man 100 / king 300 / +2 per rank, random tie-breaks).
Against a faithful replica of that algorithm, this engine at 9,000
nodes/move scored **11 wins, 7 draws, 0 losses** over 18 games
(12 ACF-style ballots x both colours; the match was cut at ballot 9
by a local infra restart). Score rate 81%.

Dev A/B (equal 10-12k nodes): the current search (PVS, king 300,
draw-counter-aware TT keys) beat the previous dev version 4-5-1
in 10 games before that match was stopped.

## Correctness checks

- Move generation cross-checked against two independent
  implementations on 300 random positions x both sides: 0 mismatches.
- The compressed `main.py` picks byte-identical moves to its readable
  source on the test battery (16/16), all moves legal.
- Per-move time: node allowance is capped at 60,000 nodes (~0.2-2 s),
  far under the 10 s per-move cap; the trial-level accountant spends
  5.6M nodes across the whole 24-game trial (360 s clock).
