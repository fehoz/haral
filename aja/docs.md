# gisaz

I wrote gisaz after the third time mega layout in measured quantities broke a release; it is one TypeScript file.

gisaz - mega layout for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gisaz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
gisaz [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
gisaz [note] quantity #2: US customary and imperial gallons differ by about 20 percent
gisaz [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
gisaz [note] quantity #4: the abbreviation m can mean metre or minute depending on con
gisaz [pass] quantity #5: dimensionless ratios still need a stated base to compare
gisaz [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
gisaz [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
gisaz [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
gisaz [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
