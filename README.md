# maqir

Small Python command for elevation lint across geographic coordinates, written so the output can be committed and diffed.

maqir - elevation lint for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/k/releases) and [wiki](https://github.com/gomyx/k/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/k
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m maqir sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
maqir [pass] point #1: polygons that cross the antimeridian need special handling
maqir [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
maqir [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
maqir [repair] point #4: ring winding order matters in GeoJSON RFC 7946
maqir [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
maqir [pass] point #6: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

maqir only handles elevation lint for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
