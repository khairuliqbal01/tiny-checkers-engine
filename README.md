# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/khairuliqbal01/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/khairuliqbal01/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python for the make.fun Tiny Checkers
bounty: bitboard move generation on the 32 dark squares, negamax
alpha-beta search with a transposition table, principal-variation
search, late-move reductions, capture extensions and quiescence,
killer/history move ordering, and iterative deepening to a fixed,
deterministic node budget (never a clock, so replays match).

Evaluation blends material with a phase-scaled king value,
piece-square tables, passed-man and mobility terms, an endgame trade
bonus, and draw shaping for the 40-ply no-capture rule: a winning side
hurries to capture before the draw lands, a losing side stalls toward
it. It plays the house ladder through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and resigns only a forced mate, to save
clock for later games.

`main.py` is the whole entry (Python 3.13, standard library only),
packed with `makefun compress` from the readable source the build
sessions wrote.
