# kuquc

A tiny Python checker: section case for INI and config files, readable in one sitting.

Section case checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/kuquc
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kuquc sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: keys outside any section are accepted by some parsers and rejected by others; and separately, section names may or may not be case-sensitive.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[FIXABLE] kuquc setting=1 keys outside any section are accepted by some parsers and re
[WARN] kuquc setting=2 section names may or may not be case-sensitive
[WARN] kuquc setting=3 inline comments after a value are part of the value for some
[OK] kuquc setting=4 line continuation with leading whitespace is a Python config
[OK] kuquc setting=5 repeated keys either override, append or raise, depending on
[WARN] kuquc setting=6 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- No release yet.
