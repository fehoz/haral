# tifeb

I wrote tifeb after the third time forwarder layout in DNS records broke a release; it is one TypeScript file.

tifeb - forwarder layout for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx tifeb sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
tifeb [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
tifeb [pass] record #2: a CNAME cannot coexist with other records at the same name
tifeb [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
tifeb [repair] record #4: wildcard records do not match names that exist with other ty
tifeb [pass] record #5: trailing dots make a name absolute; without one it may be co
tifeb [repair] record #6: TXT records longer than 255 bytes are split into several str
tifeb [repair] record #7: SPF allows at most 10 DNS lookups during evaluation
tifeb [note] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tifeb only handles forwarder layout for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
