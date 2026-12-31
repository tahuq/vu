# xibit

xibit is a Python utility that inspects URLs for localhost quota issues and returns a precise exit code.

xibit - localhost quota for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xibit sample.url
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
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
xibit [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
xibit [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
xibit [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xibit [note] URL #4: internationalized domain names are compared in punycode form
xibit [pass] URL #5: query parameter order is not significant to most servers but
xibit [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
xibit [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
xibit [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
xibit [note] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
