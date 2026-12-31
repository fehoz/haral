# geric

geric checks TLS certificates for csr checkup problems and prints a short, stable report you can diff in CI.

geric - csr checkup for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m geric sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
geric [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
geric [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
geric [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
geric [repair] certificate #4: intermediate certificates must be sent by the server; client
geric [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
geric [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
geric [note] certificate #7: PEM bundles can hold certificates in any order, but servers 
geric [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
