# tiny checkers engine

A checkers (English draughts, OpenSpiel dialect) engine in one stdlib-only Python file.
`main.py` is the kit's makefun-compress stub around an LZMA stream of the real source (all counted in the 4,096 bytes).

- Search: negamax alpha-beta, iterative deepening, transposition table, capture-only quiescence (forced captures).
- Board: 32-square bitboards for capture detection and step generation; incremental piece-square eval plus a mobility term.
- Determinism: fixed node counts only (no clock, no randomness); the node budget is shared across a trial's games.
- Single legal move: played without search. Falls back to the first legal move if the engine's move is ever not legal.

License: MIT.
