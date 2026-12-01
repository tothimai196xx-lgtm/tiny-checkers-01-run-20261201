# Tiny checkers engine (4 KB of Python)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tothimai196xx-lgtm/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tothimai196xx-lgtm/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Built for [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201) on make.fun. Referral code: `wxz47nrz`.

Bitboard alpha-beta checkers engine (English draughts, OpenSpiel dialect)
for the make.fun tiny-checkers bounty. One file, standard library only.

- Bitboard move generation (compulsory captures, multi-jumps, crowning
  ends the move), validated by perft against an independent reference.
- PVS alpha-beta with transposition table, killer moves, history table,
  LMR and capture-only quiescence; iterative deepening to a fixed total
  node budget (20,000 nodes a move, tapered by game ply), never a clock,
  so replays are deterministic.
- Evaluation: material (man 100, king 130) + piece-square tables +
  a trade term, side-to-move tempo.

Run: `MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py`

## Validation (local, kit env + scorer)

- Perft from the start position: 7 / 49 / 302 / 1469 (depths 1-4),
  matching an independent string-board implementation on 60 random
  positions; make/unmake and Zobrist hashing checked for consistency.
- Practice trial-0 (kit env, local): Elo 1201, 6 won / 12 drawn / 6 lost.
- Practice trial-1 (kit env, local): Elo 1278, 3 won / 16 drawn / 5 lost.
- Fixed-level match vs house depth-8 (same seed): 5 won / 13 drawn /
  6 lost, Elo 1224; vs house depth-4: 16 won / 8 drawn / 0 lost.
- Head-to-head vs a depth-7 baseline built from the RULES description:
  14/16 (12 won / 4 drawn / 0 lost, two batches of 8: 6.5/8 + 7.5/8).
- Determinism: the same positions always give the same moves
  (fixed node budget, no clock, no unseeded randomness).
