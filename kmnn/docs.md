# nupaw

nupaw is a TypeScript utility that inspects version strings for lte hygiene issues and returns a precise exit code.

nupaw - lte hygiene for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx nupaw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
nupaw [repair] version #1: pre-release versions sort before the release with the same c
nupaw [pass] version #2: numeric pre-release identifiers compare numerically, others 
nupaw [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
nupaw [repair] version #4: build metadata after + is ignored for precedence
nupaw [note] version #5: a leading v is common in tags but not part of the semver gra
nupaw [pass] version #6: leading zeros in numeric fields are invalid
nupaw [pass] version #7: pre-release versions sort before the release with the same c
nupaw [repair] version #8: numeric pre-release identifiers compare numerically, others 
nupaw [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nupaw only handles lte hygiene for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
