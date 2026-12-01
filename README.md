# Rubik's Cube solver

A two-phase (Kociemba) solver for the 3x3x3 cube, written from scratch in
plain JavaScript (Node 22, no dependencies, nothing installed).

- Reads `/input/<id>/cube.txt` (54 facelets, Kociemba order) and writes
  `/output/<id>/solution.txt` for every instance.
- Builds all move and pruning tables at runtime by BFS (no table files),
  so the repository stays small.
- Phase 1 walks to the subgroup `<U, D, R2, F2, L2, B2>` by iterative
  deepening; every phase-1 solution is immediately tried in phase 2, and
  the search keeps going for shorter solutions until a fixed node budget
  is spent. Each phase-2 attempt is capped, so a dead-end G1 state cannot
  eat the whole budget.
- The budget is a node count, never wall time, so two runs produce
  byte-identical output (deterministic).

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/yp295/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/yp295/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
