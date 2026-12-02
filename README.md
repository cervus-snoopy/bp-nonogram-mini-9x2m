[![make.fun](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/cervus-snoopy/bp-nonogram-mini-9x2m/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/cervus-snoopy/bp-nonogram-mini-9x2m/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)

# Nonogram Solver — minimal BP-guided search (Round 3)

A nonogram solver for make.fun's [“Build the best nonogram solver, 2 December 2026” bounty](https://make.fun/bounty/nonogram-solver-01-run-20261202) ($150). `main.ts` (Node 22, no dependencies) reads every `puzzle.txt` under `MAKEFUN_INPUT_DIR` (default `/input`) and writes a `solution.txt` (`#`/` .`, one line per row) for each instance under `MAKEFUN_OUTPUT_DIR` (default `/output`). One unified weighted line DP + loopy BP (root-only, 5 sweeps) + exact propagation + minimal DFS. Deterministic; practice 6/10 (600,000), fresh sets 5–6/10 — does not meet the champion bar, held, do not submit.
