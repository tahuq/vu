# kewit

kewit exists because majorbump inventory on version strings kept going wrong in our scripts.

kewit - majorbump inventory for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kewit sample.semver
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
kewit [note] version #1: a leading v is common in tags but not part of the semver gra
kewit [repair] version #2: build metadata after + is ignored for precedence
kewit [pass] version #3: pre-release versions sort before the release with the same c
kewit [pass] version #4: leading zeros in numeric fields are invalid
kewit [note] version #5: numeric pre-release identifiers compare numerically, others 
kewit [repair] version #6: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kewit only handles majorbump inventory for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
