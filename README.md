# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mangyana1711/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mangyana1711/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python for the make.fun
tiny-checkers-01 competition (8x8 English draughts, OpenSpiel dialect).

## The engine

`main.py` is the whole entry. It is a zlib-compressed payload plus a
two-line unpacker (compression is allowed by the rules and counts toward
the 4,096 bytes). The payload is a plain Python alpha-beta engine:

- 32-square board, move generator with compulsory captures, multi-jumps,
  forward-only men, crowning ends the move.
- Iterative-deepening alpha-beta to a fixed **12,000 node budget per
  move** (never a clock, no randomness: replays are byte-identical).
- Transposition table (keyed by position + side + no-capture count),
  killer moves, history heuristic, quiescence through forced captures.
- Evaluation: the house's own terms (man 100, king 130, piece-square
  table, trade bonus when ahead) — the payload decompresses to the plain
  engine source.

## Local results (practice trials, kit env server + scorer)

| trial | Elo | W-D-L | think / 360 s clock |
|-------|-----|-------|---------------------|
| trial-0 | 1161 | 0-18-6 | 189 s |
| trial-1 | 1150 | 6-10-8 | 191 s |

Local bar: the checkers-lite baseline measured Elo 487.5. The ladder for
reference: depth-1 594, depth-2 697, depth-4 911, depth-6 1087,
depth-8 1235, nodes-32k 1285.

## Files

- `main.py` — the entry (2,983 bytes).
- `LICENSE` — MIT.

## Submission

BUILD ONLY — do not submit from this checkout. Submission needs the
build-session transcripts; see the make.fun bundle requirements.
