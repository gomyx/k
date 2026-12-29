# jugat

jugat handles address guard for email addresses and headers with no configuration and no third-party packages.

jugat - address guard for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/k/releases) and [wiki](https://github.com/gomyx/k/wiki)

## Motivation

The short version: display names with commas must be quoted. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m jugat sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/gomyx/k
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
jugat [repair] address #1: display names with commas must be quoted
jugat [pass] address #2: header lines must be folded under 998 characters
jugat [note] address #3: plus addressing (user+tag) is supported by many providers bu
jugat [repair] address #4: a valid syntax says nothing about whether the mailbox exists
jugat [note] address #5: internationalized addresses need SMTPUTF8 support end to end
jugat [pass] address #6: the local part is case-sensitive by spec but almost never in
jugat [repair] address #7: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jugat only handles address guard for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
