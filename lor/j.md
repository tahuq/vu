# kotiw

I wrote kotiw after the third time srvweight review in DNS records broke a release; it is one TypeScript file.

kotiw - srvweight review for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/vu/releases) and [wiki](https://github.com/tahuq/vu/wiki)

## Motivation

It is easy to assume this is solved. It is not: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, while wildcard records do not match names that exist with other types.

## Running it

```sh
npx kotiw sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/vu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
kotiw [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
kotiw [note] record #2: wildcard records do not match names that exist with other ty
kotiw [repair] record #3: trailing dots make a name absolute; without one it may be co
kotiw [repair] record #4: a CNAME cannot coexist with other records at the same name
kotiw [repair] record #5: TXT records longer than 255 bytes are split into several str
kotiw [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
kotiw [note] record #7: TTLs are cached by resolvers, so lowering one takes effect o
kotiw [repair] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kotiw only handles srvweight review for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
