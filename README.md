# jozok-ansi-lint

jozok-ansi-lint checks log files for ansi lint problems and prints a short, stable report you can diff in CI.

jozok-ansi-lint: compact log utility for ansi lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ansi lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jozok-ansi-lint/releases) and [wiki](https://github.com/fehoz/jozok-ansi-lint/wiki)

## Usage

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

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: timestamps come in several formats in the same file once services are mixed, and log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/jozok-ansi-lint
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
jozok-ansi-lint: line 1: ok - timestamps come in several formats in the same file once ser
jozok-ansi-lint: line 2: warn - log rotation can split one event across two files
jozok-ansi-lint: line 3: warn - multi-line stack traces break line-oriented tools
jozok-ansi-lint: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
jozok-ansi-lint: line 5: warn - time zones are often implied rather than written
jozok-ansi-lint: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
jozok-ansi-lint: line 7: fix - timestamps come in several formats in the same file once ser
jozok-ansi-lint: line 8: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
