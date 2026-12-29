# zemod

zemod handles expose score for Dockerfiles with no configuration and no third-party packages.

zemod - expose score for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/k/releases) and [wiki](https://github.com/gomyx/k/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m zemod sample.docker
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
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/k
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
zemod [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
zemod [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
zemod [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
zemod [note] instruction #4: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zemod only handles expose score for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest instruction that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
