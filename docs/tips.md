# mesoq

mesoq is a TypeScript utility that inspects dates and durations for iso fix issues and returns a precise exit code.

mesoq - iso fix for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/k/releases) and [wiki](https://github.com/gomyx/k/wiki)

## Running it

```sh
npx mesoq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/k
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
mesoq [pass] timestamp #1: the IANA time zone database changes several times a year
mesoq [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
mesoq [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
mesoq [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
mesoq [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
mesoq [note] timestamp #6: adding a month to January 31 has no single right answer
mesoq [repair] timestamp #7: the IANA time zone database changes several times a year
mesoq [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
mesoq [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
