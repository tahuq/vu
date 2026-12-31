# gizid

gizid exists because detach inventory on Dockerfiles kept going wrong in our scripts.

gizid - detach inventory for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Running it

```sh
python -m gizid sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a .dockerignore file controls what reaches the build context. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
gizid [note] instruction #1: a .dockerignore file controls what reaches the build context
gizid [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
gizid [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
gizid [repair] instruction #4: build arguments declared before FROM are only visible to FRO
gizid [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
gizid [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gizid only handles detach inventory for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
