# Using jozok-ansi-lint

This usage guide shows how to run jozok-ansi-lint on log files, from a one-off ansi lint check to a step in a CI job.

```sh
python -m jozok-ansi-lint input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
