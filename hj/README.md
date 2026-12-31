# bugez

bugez is a Python utility that inspects TOML files for dupetable outline issues and returns a precise exit code.

bugez - dupetable outline for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m bugez sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
bugez [pass] table #1: a table cannot be defined twice, even with the same keys
bugez [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
bugez [note] table #3: local date-times carry no offset and are easy to misread as 
bugez [repair] table #4: integers are 64-bit, so larger values must be strings
bugez [note] table #5: dotted keys and table headers can define the same table in c
bugez [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
bugez [note] table #7: a table cannot be defined twice, even with the same keys
bugez [note] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
bugez [repair] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bugez only handles dupetable outline for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
