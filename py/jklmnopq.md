# tujig

tujig is a TypeScript utility that inspects dates and durations for walltime rubric issues and returns a precise exit code.

tujig - walltime rubric for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while adding a month to January 31 has no single right answer.

## Running it

```sh
npx tujig sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
tujig [repair] timestamp #1: the IANA time zone database changes several times a year
tujig [note] timestamp #2: adding a month to January 31 has no single right answer
tujig [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
tujig [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
tujig [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
tujig [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
tujig [repair] timestamp #7: the IANA time zone database changes several times a year
tujig [pass] timestamp #8: adding a month to January 31 has no single right answer
tujig [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tujig only handles walltime rubric for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
