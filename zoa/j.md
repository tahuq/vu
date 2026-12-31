# wufud

wufud exists because notify layout on DNS records kept going wrong in our scripts.

wufud - notify layout for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wufud sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
wufud [note] record #1: TXT records longer than 255 bytes are split into several str
wufud [repair] record #2: trailing dots make a name absolute; without one it may be co
wufud [note] record #3: a CNAME cannot coexist with other records at the same name
wufud [pass] record #4: wildcard records do not match names that exist with other ty
wufud [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
wufud [note] record #6: SPF allows at most 10 DNS lookups during evaluation
wufud [pass] record #7: TXT records longer than 255 bytes are split into several str
wufud [pass] record #8: trailing dots make a name absolute; without one it may be co
wufud [note] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
