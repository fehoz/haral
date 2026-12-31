# vupot

vupot exists because validity roster on TLS certificates kept going wrong in our scripts.

vupot - validity roster for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vupot sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
vupot [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
vupot [note] certificate #2: intermediate certificates must be sent by the server; client
vupot [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
vupot [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
vupot [note] certificate #5: clock skew on a client makes a fresh certificate look not-ye
vupot [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
vupot [pass] certificate #7: wildcards cover exactly one label, not sub-subdomains
vupot [pass] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
