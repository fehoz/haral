# viveb

viveb exists because acre hotspot on measured quantities kept going wrong in our scripts.

viveb - acre hotspot for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Running it

```sh
npx viveb sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
viveb [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
viveb [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
viveb [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
viveb [note] quantity #4: floating-point rounding makes repeated unit conversion drift
viveb [repair] quantity #5: dimensionless ratios still need a stated base to compare
viveb [note] quantity #6: the abbreviation m can mean metre or minute depending on con
viveb [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
viveb [pass] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
