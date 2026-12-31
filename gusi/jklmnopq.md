# kotaj

kotaj is a Python utility that inspects TLS certificates for pinning scorecard issues and returns a precise exit code.

kotaj - pinning scorecard for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m kotaj sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
kotaj [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
kotaj [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
kotaj [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
kotaj [note] certificate #4: public certificate lifetimes are capped and keep getting sho
kotaj [repair] certificate #5: intermediate certificates must be sent by the server; client
kotaj [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
kotaj [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kotaj only handles pinning scorecard for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
