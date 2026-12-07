[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ykrfg/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ykrfg/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers

A deterministic checkers (English draughts) engine in a single
`main.py` of at most 4,096 bytes, built for the make.fun bounty
[tiny-checkers-01](https://make.fun/bounty/tiny-checkers-01-run-20261201).

Negamax alpha-beta search with a transposition table, capture
quiescence with its own table, fixed node budgets (never the clock),
and a tapered evaluation. Same seed, same moves, byte for byte.

## Play

`main.py` talks to the env at `MAKEFUN_ENV_URL`:

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves`
   with `POST /move {"game": n, "move": "c3d4"}`.
3. Once the game is `over`, `POST /game {}` starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## Rules of the board

Compulsory captures (free choice among them), multi-jumps continue
with the same piece, kings step one square in all four diagonals,
crowning ends the move. No legal move loses. Draw after 40 plies
with no capture, or at 400 plies. Games open from ACF 3-move ballots.

## Size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no
  other file in the repository.
- The whole tree is at most 8,192 bytes.
