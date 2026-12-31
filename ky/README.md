# vosip

I wrote vosip after the third time dedent glance in YAML documents broke a release; it is one TypeScript file.

vosip - dedent glance for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx vosip sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:fehoz/haral
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces.

## Sample output

```
vosip [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
vosip [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
vosip [repair] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
vosip [repair] document #4: a document can hold several streams separated by ---
vosip [note] document #5: anchors and aliases can expand exponentially (the billion la
vosip [note] document #6: tabs are not allowed for indentation, only spaces
vosip [repair] document #7: the Norway problem: unquoted NO, off and y become booleans u
vosip [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vosip only handles dedent glance for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
