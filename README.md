# ARC-AGI Program Synthesis

A small pure-Python program synthesis searcher for ARC-AGI style grid puzzles. Given the training pairs of a task, it searches for a sequence of up to 3 grid operations (color change, rotate, mirror, scale, shift and a few others) that maps each training input to its output, then checks that program on the test input. It compares BFS, greedy best-first search and A*.

## Run it

Standard library only. It ran on CPython 3.13; no 3.14-specific features are used.

```bash
git clone https://github.com/AlaqmarG/arc-agi-program-synthesis.git
cd arc-agi-program-synthesis
python index.py
```

A full run takes roughly 5 to 9 minutes. It prints a `Solved` or `Failed` line per task and per algorithm, then a results table. On a Windows console with a cp1252 code page the final table can crash with a `UnicodeEncodeError` (it prints `μ`). Set `PYTHONIOENCODING=utf-8` if that happens.

`Failed` means a program fit the training pairs but did not match the test output.

## Results

From a full `python index.py` run on 28 tasks in `benchmark/arc-agi_challenges.json` (CPython 3.13):

| Algorithm | Solved |
|-----------|--------|
| BFS | 20/28 |
| GBFS (Cell / Color / Meta) | 19 / 19 / 20 |
| A* (Cell / Color / Meta) | 19 / 19 / 20 |

Solve counts differ by about one task between runs because the order of operations is shuffled. The guided searches were faster than BFS in that run, but I did not keep a log of the machine or the timings, so none are listed here. `index.py` prints timings for your own machine.

The bundled tasks are a simplified set in ARC-AGI JSON format: 28 tasks, grids from 1x1 to 7x7, 1 or 2 training pairs each. These numbers are not comparable to scores on the official ARC-AGI sets.

## How it works

- `operations.py` builds candidate base operations from the first training pair only (its colors and grid sizes). It does not look at the other pairs.
- `search.py` sequences them into longer programs (`bfs` with `max_complexity=3`, `gbfs_search`, `a_star_search`) and `validate_program` accepts a program only if it fits all training pairs.
- `heuristics.py` has three heuristics: a cell mismatch sum with size penalties, a color/shape distance (`max` over training examples), and a meta heuristic that takes the max of the two.
- `program.py` defines the programs and their costs. Costs can be changed in `Program.op_costs`.

Operations that are implemented: `ColorChange`, `Mirror`, `Rotate`, `SwapColors`, `Scale2x2`, `Scale3x3`, `Scale2x1`, `Scale1x2`, `PositionalShift`, `DiagonalReflection`, and `Sequence` to chain them.

## Limits

- The heuristics are not proven admissible, so A* is not guaranteed to return the cheapest program.
- BFS is only exhaustive up to 3 operations. Only A* keeps a visited set.
- Some unsolved tasks are programs that fit the training pairs but fail on the test pair, so they are not all missing operations.
- `op_costs` and `__str__` mention `ResizeIrregular`, `ColorMapMultiple` and `ScaleWithColorMap`, but they are not implemented or generated.
- No tests.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md); security reports go through [SECURITY.md](SECURITY.md).

## Files

```
index.py        benchmark runner and results table
program.py      program representation, execution, costs
search.py       BFS, GBFS, A*
heuristics.py   heuristic functions
operations.py   base operation generation
data.py         data loading
benchmark/      28 tasks and their solutions
```

## License

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The task format comes from the ARC-AGI benchmark by François Chollet (https://arcprize.org/).
