[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/rwei28883-beep/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/rwei28883-beep/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers

A complete English-draughts (checkers) engine in 3,072 bytes of Python,
built for the make.fun "tiny-checkers-01" bounty (4 KB limit).

`main.py` is a self-extracting archive: a two-line zlib/base85 loader
inflates the engine source and executes it. Pure Python 3.13 standard
library, no model calls, fully deterministic (fixed node budgets only,
never clock-based), so trials replay byte-for-byte.

## Design

- Board: 32-square list; precomputed step/jump tables plus a jump-midpoint
  lookup; recursive multi-capture generation (compulsory captures,
  crowning ends the move).
- Search: negamax alpha-beta with principal-variation search, iterative
  deepening under a per-move node allowance drawn from a trial-level
  accountant (5.6M nodes over the whole trial, 5k-60k per move),
  transposition table (Zobrist keys; the no-capture counter is mixed in
  near the 40-ply draw boundary), capture-only quiescence (a leaf never
  sits on a capture position), killer and history move ordering.
- Evaluation: man 100, king 300, advancement and file piece-square terms,
  back-rank guard, king centrality, and an endgame term that amplifies a
  material lead as pieces come off.

## Protocol

The engine reads `MAKEFUN_ENV_URL` and plays the whole trial over the
environment's `/game` and `/move` endpoints. See TEST.md for measured
results.
