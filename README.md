# 64-Maze Blitz: Fastest Python Solver

[![make.fun](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/c/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/daviddika/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/rank.svg)](https://make.fun/c/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/daviddika/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/reward.svg)](https://make.fun/c/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

Entry for the [64-Maze Blitz: Fastest Python Solver Wins](https://make.fun/c/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142) bounty on [make.fun](https://make.fun).

## What it does

`main.py` (Python 3.13, standard library only, no network) reads a batch of
2D grid mazes from `/input/<id>.in` and writes one line per maze to
`/output/<id>.out`: the minimum number of 4-directional steps from `S` to
`E`, or `-1` if unreachable.

Input format: line 1 is `T` (1..64). Each maze begins with `R C`
(2 <= R, C <= 120), followed by `R` lines of `C` characters (`.` open,
`#` wall, `S` start, `E` exit). Each hidden test runs under a 0.75 second
cap; fastest total CPU time wins.

## How it is fast

- **Bidirectional layer-by-layer BFS** over a flat grid padded with walls,
  always expanding the smaller frontier first. The search stops the moment
  the two frontiers meet, and finishes fast when one side exhausts
  (unreachable maze, e.g. `S`/`E` shut in a small pocket).
- **One distance list, one byte read per neighbour:** distances are stored
  as `0` = unvisited, `+(d+1)` reached from `S`, `-(d+1)` reached from `E`,
  so a neighbour costs a single list read; the wall test only fires for
  unvisited cells. The padded grid is built with C-speed `bytes.translate`.
- **Fast I/O:** the whole input is read and split in C; answers are joined
  once and written as bytes.

Measured on this machine (cold `python3` process, file I/O, median of 7):

| input | this solver | plain BFS |
|---|---|---|
| practice test, 40 mazes, ~212k cells | 0.050 s | 0.060 s |
| 64 open 120x120 mazes, 921,600 cells | 0.124 s | 0.145 s |
| 26 pocket-unreachable 120x120 mazes | 0.031 s | 0.135 s |

Plain-BFS interpreter start-up alone (`python3 -c "pass"`) is ~0.027 s, so
the solver's own work on the practice test is ~0.023 s. Every case above
is far inside the 0.75 s cap.

## Correctness

- Public sample: `8`, `-1` — pass.
- All 3 kit examples (`ex1-brief`, `ex2-edges`, `p1-practice`) — pass.
- 300 random single mazes plus 30 random batches of 64 mazes (1,920
  mazes: random/dense walls, open grids, rooms, serpentine corridors,
  pocket-unreachable) — all match a simple reference BFS.
- Two runs on the same inputs write byte-identical outputs.

## Run it

In the grading sandbox the program is run as `python3 main.py` with the
test case mounted at `/input/<id>.in`; it writes `/output/<id>.out`.
For a local check, pipe a batch on stdin instead:

```sh
python3 main.py < sample.txt
```

## License

MIT. See [LICENSE](LICENSE).
