# Tiny Checkers — 4 KB Engine

[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Amiou9/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Amiou9/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

Entry for the make.fun competition **The strongest checkers engine in 4 KB
of Python, 1 December 2026** (`tiny-checkers-01-run-20261201`).

`main.py` is the whole engine: English draughts under OpenSpiel rules, played
through the env at `MAKEFUN_ENV_URL`. It searches with iterative-deepening
alpha-beta (fixed 40,000-node budget per move, never a clock), capture
quiescence, a transposition table, and a material + advancement + centre
evaluation — so every trial replays move for move.

`engine.py` is the readable source `main.py` was packed from with
`makefun compress`; it is not part of the submitted snapshot.

## Run

```sh
python3 main.py
```
