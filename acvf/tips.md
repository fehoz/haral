# bujez

bujez checks color values for hwb scorecard problems and prints a short, stable report you can diff in CI.

bujez - hwb scorecard for color values, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bujez sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
bujez [note] color #1: alpha may be written as 0-1 or as a percentage
bujez [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
bujez [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
bujez [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
bujez [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
bujez [repair] color #6: named CSS colors differ slightly from X11 names with the sam
bujez [repair] color #7: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bujez only handles hwb scorecard for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
