# kacez

kacez checks dates and durations for rfc2822 measure problems and prints a short, stable report you can diff in CI.

kacez - rfc2822 measure for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, the IANA time zone database changes several times a year.

## Running it

```sh
npx kacez sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
kacez [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
kacez [repair] timestamp #2: the IANA time zone database changes several times a year
kacez [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
kacez [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
kacez [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
kacez [pass] timestamp #6: adding a month to January 31 has no single right answer
kacez [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
kacez [note] timestamp #8: the IANA time zone database changes several times a year
kacez [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kacez only handles rfc2822 measure for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
