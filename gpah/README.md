# wuruj

wuruj exists because microsec scorecard on dates and durations kept going wrong in our scripts.

wuruj - microsec scorecard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wuruj sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
wuruj [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
wuruj [pass] timestamp #2: the IANA time zone database changes several times a year
wuruj [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
wuruj [pass] timestamp #4: adding a month to January 31 has no single right answer
wuruj [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
wuruj [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
wuruj [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
wuruj [pass] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
