# rofaw

rofaw checks color values for apca checkup problems and prints a short, stable report you can diff in CI.

rofaw - apca checkup for color values, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rofaw sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, alpha may be written as 0-1 or as a percentage.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
rofaw [pass] color #1: named CSS colors differ slightly from X11 names with the sam
rofaw [repair] color #2: alpha may be written as 0-1 or as a percentage
rofaw [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
rofaw [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
rofaw [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
rofaw [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
rofaw [repair] color #7: named CSS colors differ slightly from X11 names with the sam
rofaw [note] color #8: alpha may be written as 0-1 or as a percentage
rofaw [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rofaw only handles apca checkup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
