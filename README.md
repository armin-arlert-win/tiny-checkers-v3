# Tiny Checkers v3

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/armin-arlert-win/tiny-checkers-v3/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/armin-arlert-win/tiny-checkers-v3/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 2,709 bytes of Python (LZMA-packed `main.py`, readable
source kept beside it as `source.py`, uncommitted).

## How it plays

- 32-square board with precomputed step/jump tables; full legal move
  generation including compulsory multi-jumps and crowning ends the move.
- Principal variation search with a transposition table, killer moves,
  history heuristic, late move reduction, reverse futility pruning, and
  capture quiescence, under a fixed node budget per move (never a clock,
  so every trial replays identically).
- Tapered evaluation: material (man 100, king 260), piece-square tables
  for men and kings, mobility, tempo, and endgame terms (king
  centralisation, promotion races, lone-piece penalties). The weights were
  fitted by distilling the engine's own depth-8 search over ~500 self-play
  positions; the fitted king value (334) was clamped to 260 and the other
  fitted weights were rejected as collinear (mobility 28, king-PST −24).
- Node budgets adapt to the opponent's rating, handicap, and piece count
  from the game info only (6k–20k nodes, more in the endgame and when
  giving odds). Draw-aware: as the 40-ply no-capture limit nears, a
  losing side is steered toward the draw and a winning side keeps its edge.

## Local results

Measured in-session against house-style alpha-beta opponents (man 100,
king 130, piece-square eval, the ladder's published ratings) on balanced
3-ply ballots: 7W-0D-1L vs depth-6 (rated 1087), 4W-1D-3L vs depth-8
(rated 1235), 5W-1D-0L vs nodes-32k (rated 1285) — combined Elo estimate
≈ 1534 over 22 games, above the previous v2's local 1299 and the v1
board entry's 1061. Engine think time averaged 0.25 s/move, well inside
the trial clock.

<sub>Entered on [make.fun](https://make.fun/?ref=r8j1sy7t&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
