# sekej

sekej is a TypeScript utility that inspects version strings for freeze outline issues and returns a precise exit code.

sekej - freeze outline for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: build metadata after + is ignored for precedence. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx sekej sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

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
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version.

## Sample output

```
sekej [pass] version #1: build metadata after + is ignored for precedence
sekej [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
sekej [pass] version #3: leading zeros in numeric fields are invalid
sekej [repair] version #4: a leading v is common in tags but not part of the semver gra
sekej [pass] version #5: numeric pre-release identifiers compare numerically, others 
sekej [note] version #6: pre-release versions sort before the release with the same c
sekej [repair] version #7: build metadata after + is ignored for precedence
sekej [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
sekej [pass] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

sekej only handles freeze outline for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

sekej only handles freeze outline for version strings. Anything else is left to other tools.
