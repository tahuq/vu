# zexew

I wrote zexew after the third time valuelen scorecard in TOML files broke a release; it is one Python file.

zexew - valuelen scorecard for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Running it

```sh
python -m zexew sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
zexew [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
zexew [note] table #2: integers are 64-bit, so larger values must be strings
zexew [repair] table #3: a table cannot be defined twice, even with the same keys
zexew [note] table #4: inline tables cannot span multiple lines in TOML 1.0
zexew [repair] table #5: dotted keys and table headers can define the same table in c
zexew [note] table #6: local date-times carry no offset and are easy to misread as 
zexew [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
zexew [note] table #8: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
