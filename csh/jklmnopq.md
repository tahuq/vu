# qegis

qegis exists because clipping baseline on color values kept going wrong in our scripts.

qegis - clipping baseline for color values, in Python


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m qegis sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/tahuq/vu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
qegis [note] color #1: alpha may be written as 0-1 or as a percentage
qegis [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
qegis [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
qegis [repair] color #4: named CSS colors differ slightly from X11 names with the sam
qegis [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
qegis [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
qegis [note] color #7: alpha may be written as 0-1 or as a percentage
qegis [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
qegis [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qegis only handles clipping baseline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

qegis only handles clipping baseline for color values. Anything else is left to other tools.
