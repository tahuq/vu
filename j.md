# qezeh

qezeh checks email addresses and headers for sender baseline problems and prints a short, stable report you can diff in CI.

qezeh - sender baseline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Running it

```sh
python -m qezeh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: internationalized addresses need SMTPUTF8 support end to end, while header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted.

## Sample output

```
qezeh [note] address #1: internationalized addresses need SMTPUTF8 support end to end
qezeh [note] address #2: header lines must be folded under 998 characters
qezeh [pass] address #3: a valid syntax says nothing about whether the mailbox exists
qezeh [pass] address #4: the local part is case-sensitive by spec but almost never in
qezeh [note] address #5: plus addressing (user+tag) is supported by many providers bu
qezeh [pass] address #6: display names with commas must be quoted
qezeh [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
qezeh [repair] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qezeh only handles sender baseline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
