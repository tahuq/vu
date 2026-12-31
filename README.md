# jigiv

jigiv exists because cert roster on TLS certificates kept going wrong in our scripts.

jigiv - cert roster for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jigiv sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
jigiv [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
jigiv [pass] certificate #2: intermediate certificates must be sent by the server; client
jigiv [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
jigiv [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
jigiv [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
jigiv [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
jigiv [note] certificate #7: PEM bundles can hold certificates in any order, but servers 
jigiv [note] certificate #8: intermediate certificates must be sent by the server; client
jigiv [pass] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
