# quluw

With a default limit of 5465 findings, quluw runs null ratio checks on SQL statements and prints findings you can diff; it is plain Python with no dependencies.

quluw: compact sql utility for null ratio (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about null ratio
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/quluw/releases) and [wiki](https://github.com/fehoz/quluw/wiki)

## Usage

```sh
python -m quluw input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a trailing semicolon is optional in some clients and required in others, and identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/quluw
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters.

## Example report

```
quluw: statement 1: ok - a trailing semicolon is optional in some clients and require
quluw: statement 2: fix - identifier quoting differs between dialects (double quotes, 
quluw: statement 3: fix - string literals may contain semicolons
quluw: statement 4: ok - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
