# vujih

vujih is a TypeScript utility that inspects version strings for grammar sanity issues and returns a precise exit code.

vujih - grammar sanity for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vujih sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vujih [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
vujih [repair] version #2: a leading v is common in tags but not part of the semver gra
vujih [pass] version #3: pre-release versions sort before the release with the same c
vujih [note] version #4: leading zeros in numeric fields are invalid
vujih [repair] version #5: build metadata after + is ignored for precedence
vujih [repair] version #6: numeric pre-release identifiers compare numerically, others 
vujih [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
vujih [repair] version #8: a leading v is common in tags but not part of the semver gra
vujih [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vujih only handles grammar sanity for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
