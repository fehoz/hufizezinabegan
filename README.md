# xoxiv

xoxiv grew out of a script I kept copying between projects to handle jsonl guard in log files.

xoxiv: compact log utility for jsonl guard (python)


## Links

- [Releases](https://github.com/fehoz/hufizezinabegan/releases) and [wiki](https://github.com/fehoz/hufizezinabegan/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/hufizezinabegan
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xoxiv input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools.

## Example report

```
xoxiv: line 1: ok - log rotation can split one event across two files
xoxiv: line 2: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
xoxiv: line 3: ok - ANSI colour codes end up in files when a TTY is detected wro
xoxiv: line 4: fix - timestamps come in several formats in the same file once ser
xoxiv: line 5: fix - time zones are often implied rather than written
xoxiv: line 6: ok - multi-line stack traces break line-oriented tools
xoxiv: line 7: fix - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
