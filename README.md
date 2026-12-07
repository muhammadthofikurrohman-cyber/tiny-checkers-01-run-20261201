[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/muhammadthofikurrohman-cyber/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/muhammadthofikurrohman-cyber/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01: 4 KB checkers engine

An 8x8 English-draughts engine in a single `main.py` (3,563 bytes):
negamax alpha-beta with a transposition table, killer/history ordering,
late-move reductions, capture quiescence, and a tuned evaluation
(material, advancement, centre, back-rank, trapped-man, simplification,
40-ply draw awareness). Fixed 26,000-node budget per move, fully
deterministic — no clock, no randomness. Python 3.13 standard library only.

`main.py` is an lzma-compressed payload plus unpacker (compression is
explicitly allowed by the bounty rules; the payload and unpacker both
count toward the 4,096-byte limit). The readable source it unpacks is
the golfed engine plus the env adapter; it plays through the env at
`MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`) and exits on `done`.

Practice trial-0 (local kit env, official scorer): Elo 1138, 8W/11D/5L.
