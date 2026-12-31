# xuqeq

xuqeq exists because volume verdict on Dockerfiles kept going wrong in our scripts.

xuqeq - volume verdict for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m xuqeq sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
xuqeq [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
xuqeq [note] instruction #2: a .dockerignore file controls what reaches the build context
xuqeq [pass] instruction #3: build arguments declared before FROM are only visible to FRO
xuqeq [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
xuqeq [note] instruction #5: the latest tag is mutable and breaks reproducible builds
xuqeq [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
xuqeq [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
xuqeq [pass] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xuqeq only handles volume verdict for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
