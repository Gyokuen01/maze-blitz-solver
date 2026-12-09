# 64-Maze Blitz — Fastest Python Solver

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.13](https://img.shields.io/badge/Python-3.13-blue.svg)](main.py)
[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/Gyokuen01/maze-blitz-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/Gyokuen01/maze-blitz-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

Entry for the make.fun bounty
**"64-Maze Blitz: Fastest Python Solver Wins"**
(`u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142`).

`main.py` reads a batch of 2D grid mazes and writes the minimum number of
4-directional steps from `S` to `E` per maze, or `-1` if unreachable.

## Usage

```sh
# Sample check (stdin -> stdout)
python3 main.py < sample.txt | python3 check_sample.py

# Grading mode (stdin closed): reads /input/<id>.in, writes /output/<id>.out
python3 main.py
```

Input format: line 1 is integer `T` (1..64); each maze starts with `R C`,
then `R` lines of `C` characters (`.`, `#`, `S`, `E`).

## How it is fast

* A wall-free maze is answered in O(1) with Manhattan distance.
* Otherwise a **bidirectional BFS**, expanding one layer per side per
  round (lockstep) with exact distance arrays on both sides. Lockstep
  is what keeps the first meeting the shortest path — expanding the
  smaller frontier instead can overestimate, so it is not used.
* The two sides keep separate distance arrays (walls lazily marked
  `-2` in both); a shared visited set would hide meetings where one
  side reached the cell first.
* The grid is padded with a wall border, so the inner loop needs no
  bounds checks.

## Local results (Python 3.12, best of 5, in-process CPU)

| Case | Time |
| --- | --- |
| `ex1-brief` (sample) | ~0.01 ms |
| `ex2-edges` (15 edge cases) | ~0.24 ms |
| `p1-practice` (40 mazes) | ~21 ms |
| Synthetic 64× open 120×120 | ~0.2 ms (Manhattan path) |
| Synthetic 64× random 20% walls 120×120 | ~180 ms |
| Synthetic 64× serpentine 120×120 | ~235 ms |

All three public examples produce byte-identical output to the
references, the sample check passes, and two runs are byte-identical.
