# rodan

rodan is a TypeScript utility that inspects version strings for betanum lineage issues and returns a precise exit code.

rodan - betanum lineage for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rodan sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
rodan [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
rodan [pass] version #2: numeric pre-release identifiers compare numerically, others 
rodan [repair] version #3: leading zeros in numeric fields are invalid
rodan [pass] version #4: pre-release versions sort before the release with the same c
rodan [repair] version #5: a leading v is common in tags but not part of the semver gra
rodan [note] version #6: build metadata after + is ignored for precedence
rodan [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
rodan [pass] version #8: numeric pre-release identifiers compare numerically, others 
rodan [pass] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
