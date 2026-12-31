# zesej

zesej checks email addresses and headers for datacmd leak problems and prints a short, stable report you can diff in CI.

zesej - datacmd leak for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zesej sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
zesej [note] address #1: header lines must be folded under 998 characters
zesej [note] address #2: the local part is case-sensitive by spec but almost never in
zesej [pass] address #3: display names with commas must be quoted
zesej [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
zesej [note] address #5: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zesej only handles datacmd leak for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
