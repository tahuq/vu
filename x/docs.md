# hocoz

I wrote hocoz after the third time capadd breakdown in Dockerfiles broke a release; it is one Python file.

hocoz - capadd breakdown for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m hocoz sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
hocoz [repair] instruction #1: build arguments declared before FROM are only visible to FRO
hocoz [pass] instruction #2: a .dockerignore file controls what reaches the build context
hocoz [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
hocoz [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
hocoz [note] instruction #5: the latest tag is mutable and breaks reproducible builds
hocoz [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
hocoz [repair] instruction #7: build arguments declared before FROM are only visible to FRO
hocoz [repair] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hocoz only handles capadd breakdown for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
