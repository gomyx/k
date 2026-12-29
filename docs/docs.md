# jaxoh

jaxoh: point it at your TOML files, get a list of dotted audit findings, nothing more.

jaxoh - dotted audit for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/k/releases) and [wiki](https://github.com/gomyx/k/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/k
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jaxoh sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
jaxoh [pass] table #1: a table cannot be defined twice, even with the same keys
jaxoh [note] table #2: dotted keys and table headers can define the same table in c
jaxoh [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
jaxoh [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
jaxoh [pass] table #5: integers are 64-bit, so larger values must be strings
jaxoh [repair] table #6: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jaxoh only handles dotted audit for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
