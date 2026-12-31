# nuhip

I wrote nuhip after the third time zeroone rollup in version strings broke a release; it is one TypeScript file.

nuhip - zeroone rollup for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Running it

```sh
npx nuhip sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
nuhip [repair] version #1: leading zeros in numeric fields are invalid
nuhip [repair] version #2: numeric pre-release identifiers compare numerically, others 
nuhip [note] version #3: a leading v is common in tags but not part of the semver gra
nuhip [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
nuhip [pass] version #5: pre-release versions sort before the release with the same c
nuhip [note] version #6: build metadata after + is ignored for precedence
nuhip [pass] version #7: leading zeros in numeric fields are invalid
nuhip [pass] version #8: numeric pre-release identifiers compare numerically, others 
nuhip [repair] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
