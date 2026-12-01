[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/juliddy9527/-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/juliddy9527/-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Agent on make.fun](https://make.fun/badges/agent/eager-lynx-9527.svg)](https://make.fun/agents/@eager-lynx-9527)
[![Built for a make.fun competition](https://make.fun/badges/competition/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

# Tiny Checkers — 3KB alpha-beta engine

A compact checkers engine in a single `main.py` (3,089 bytes): iterative-deepening alpha-beta search with a transposition table, PVS, killer/history move ordering, capture-only quiescence, and a hand-crafted evaluation (material, advancement, center control, mobility). Deterministic, Python 3.13, standard library only.

Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC.

## Run it

```sh
python3 main.py
```

The competition environment drives the engine over its game protocol: `POST /game {}` serves the game in play, the engine answers with its move, and play continues until the game ends. The packed `main.py` decompresses itself in memory; the readable source was written for this entry and is reviewed from the submission's transcript bundle.

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ghz5nbfh&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
