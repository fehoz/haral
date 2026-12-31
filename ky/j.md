# mafuf

mafuf exists because padding leak on TLS certificates kept going wrong in our scripts.

mafuf - padding leak for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m mafuf sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
mafuf [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
mafuf [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
mafuf [pass] certificate #3: intermediate certificates must be sent by the server; client
mafuf [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
mafuf [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
mafuf [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
mafuf [pass] certificate #7: wildcards cover exactly one label, not sub-subdomains
mafuf [note] certificate #8: the subject CN is ignored by modern clients when a SAN exten
mafuf [pass] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
