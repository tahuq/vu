# zofis

zofis checks Dockerfiles for bind ranking problems and prints a short, stable report you can diff in CI.

zofis - bind ranking for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Running it

```sh
python -m zofis sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, the latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
zofis [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
zofis [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
zofis [repair] instruction #3: build arguments declared before FROM are only visible to FRO
zofis [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
zofis [repair] instruction #5: each RUN line creates a layer, so cleanup in a later line do
zofis [repair] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zofis only handles bind ranking for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
