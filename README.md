# checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/1667716658/checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/1667716658/checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An 8x8 English draughts engine in at most 4,096 bytes of Python 3.13
(standard library only): bitboard move generation with forced captures and
multi-jumps, iterative-deepening alpha-beta search to a fixed node budget
(deterministic, no clock, no randomness), transposition table, capture
quiescence, and a piece-square evaluation. `main.py` is a packed
(zlib/base85) single file; it talks to the environment at
`MAKEFUN_ENV_URL`: `POST /game {}` serves the game in play and
`POST /move {"game": n, "move": "..."}` sends a move as a square
path such as `c3d4` or `a3c5e7`.

## Run it

```sh
python3 main.py
```

## License

MIT, see `LICENSE`.

---
Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
