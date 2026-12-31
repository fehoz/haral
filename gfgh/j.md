# volun

volun checks DNS records for iterations layout problems and prints a short, stable report you can diff in CI.

volun - iterations layout for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx volun sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
volun [note] record #1: SPF allows at most 10 DNS lookups during evaluation
volun [pass] record #2: trailing dots make a name absolute; without one it may be co
volun [note] record #3: wildcard records do not match names that exist with other ty
volun [pass] record #4: a CNAME cannot coexist with other records at the same name
volun [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
volun [note] record #6: TXT records longer than 255 bytes are split into several str
volun [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
volun [pass] record #8: trailing dots make a name absolute; without one it may be co
volun [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
