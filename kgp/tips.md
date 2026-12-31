# jipuf

jipuf is a TypeScript utility that inspects measured quantities for tebi survey issues and returns a precise exit code.

jipuf - tebi survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx jipuf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
jipuf [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
jipuf [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
jipuf [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
jipuf [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
jipuf [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
jipuf [pass] quantity #6: dimensionless ratios still need a stated base to compare
jipuf [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
jipuf [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
jipuf [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jipuf only handles tebi survey for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
