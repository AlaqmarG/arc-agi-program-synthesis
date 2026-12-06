# Contributing

This is a small personal project, but issues and pull requests are welcome.

## Set up

- Needs Python 3.13 or newer and nothing else. There are no dependencies.
- `git clone https://github.com/AlaqmarG/arc-agi-program-synthesis.git`

## Check your change

- There is no test suite yet. Run the benchmark: `python index.py`
- A full run takes several minutes and prints a `Solved` or `Failed` line per task, then a results table.
- On Windows, set `PYTHONIOENCODING=utf-8` if the final table raises a `UnicodeEncodeError`.
- Solve counts vary by about one task between runs because the operation order is shuffled.

## Branches and pull requests

- Branch from `main`, for example `fix-mirror-op` or `docs-readme`.
- Open a pull request against `main` and fill in the template.
- Pull requests need one approving review before they are merged.
- Keep a pull request to one change. Say what you ran to check it.

## Commit messages

- Short, imperative subject line. A `feat:`, `fix:`, `refactor:` or `docs:` prefix is common in the history, but not required.
- Example: `fix: handle empty grids in get_base_operations`

## Licence

By contributing you agree your work is released under the Apache License 2.0 (see `LICENSE`).
