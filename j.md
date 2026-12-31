# qaxok

I wrote qaxok after the third time holiday review in dates and durations broke a release; it is one TypeScript file.

qaxok - holiday review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qaxok sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
qaxok [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
qaxok [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
qaxok [repair] timestamp #3: adding a month to January 31 has no single right answer
qaxok [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
qaxok [pass] timestamp #5: the IANA time zone database changes several times a year
qaxok [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
qaxok [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
qaxok [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qaxok only handles holiday review for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
