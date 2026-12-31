# qatit

I wrote qatit after the third time bracket metrics in TOML files broke a release; it is one Python file.

qatit - bracket metrics for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Running it

```sh
python -m qatit sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
qatit [note] table #1: integers are 64-bit, so larger values must be strings
qatit [repair] table #2: dotted keys and table headers can define the same table in c
qatit [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
qatit [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
qatit [repair] table #5: local date-times carry no offset and are easy to misread as 
qatit [repair] table #6: a table cannot be defined twice, even with the same keys
qatit [note] table #7: integers are 64-bit, so larger values must be strings
qatit [note] table #8: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
