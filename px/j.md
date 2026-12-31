# diwir

I wrote diwir after the third time giga assay in measured quantities broke a release; it is one TypeScript file.

diwir - giga assay for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx diwir sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while dimensionless ratios still need a stated base to compare.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
diwir [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
diwir [repair] quantity #2: dimensionless ratios still need a stated base to compare
diwir [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
diwir [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
diwir [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
diwir [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
diwir [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
diwir [note] quantity #8: dimensionless ratios still need a stated base to compare
diwir [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
