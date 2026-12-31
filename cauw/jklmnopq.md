# sepal

I wrote sepal after the third time pushstate outline in URLs broke a release; it is one Python file.

sepal - pushstate outline for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sepal sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
sepal [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sepal [note] URL #2: internationalized domain names are compared in punycode form
sepal [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
sepal [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
sepal [repair] URL #5: query parameter order is not significant to most servers but
sepal [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
sepal [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sepal [pass] URL #8: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
