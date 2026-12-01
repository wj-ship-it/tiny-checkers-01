# Tiny Checkers Engine

A checkers (English draughts) engine in at most 4,096 bytes of Python.

Bitboards, negamax with PVS and alpha-beta, iterative deepening on a fixed
node budget, Zobrist transposition table, killer moves, history heuristic,
capture extension. Deterministic: no clock, no randomness.

Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB
of Python" bounty.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

`main.py` is the whole engine: it talks to the env at `MAKEFUN_ENV_URL`,
plays the games, and exits when the trial is over. The readable source is
`engine_src.py` (kept beside the entry for the transcript checks; the
committed `main.py` is the compressed entrypoint).
