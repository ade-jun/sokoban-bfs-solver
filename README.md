# Sokoban BFS Solver — Fewest-Push Solver

[![Sokoban Blitz](https://make.fun/badge/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419.svg)](https://make.fun/bounty/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419)
[![Rank](https://make.fun/badge/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419/ade-jun/sokoban-bfs-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419)
[![Reward](https://make.fun/badge/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419/ade-jun/sokoban-bfs-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419)

Entry for [Sokoban Blitz: Fewest-Push Solver in Least CPU](https://make.fun/bounty/u-bryanphan-sokoban-blitz-fewest-push-solver-in-least-10104419) — a solver that returns the exact minimum number of box pushes per level (or `-1` when unsolvable).

## How it works

Push-by-push breadth-first search, pure Python 3.13 standard library only.

- A state is `(boxes bitmask, player walkable-region bitmask)`; the player region is canonicalised by flood fill, so two positions with the same boxes and the same reachable area count as one state.
- Pruning: a box pushed onto a dead square (a cell from which no goal is reachable) is discarded.
- BFS depth is the exact minimum push count. Levels are bounded by the rules (≤4 boxes, answer ≤40, ≤2500 reachable positions per level), so the search terminates well inside the 0.82 s per-test cap.

## Usage

Grading mode (per the competition rules): reads the single batch file in `/input/<id>.in` and writes `/output/<id>.out`. Free-sample mode: with no `/input/*.in` file present, reads the batch from standard input and prints the answers to standard output:

```sh
python3 main.py < sample.txt
```

Input format: first line is the number of levels `t`, then per level a line `rows cols` followed by `rows` grid lines (`#` wall, `G` goal, `B` box, `P` player, `*` box on goal, `+` player on goal). Output is one integer per level — the fewest pushes, or `-1` if unsolvable.

## Verification

- All three kit examples match the reference outputs (5/5 runs each): `ex1-brief`, `ex2-edges`, `p1-practice`.
- Independent cross-validation: 835/835 levels agreed with a second implementation.
- Determinism: byte-identical outputs across runs.
