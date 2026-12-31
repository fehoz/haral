# viwot

viwot is a Python utility that inspects geographic coordinates for azimuth sanity issues and returns a precise exit code.

viwot - azimuth sanity for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/haral/releases) and [wiki](https://github.com/fehoz/haral/wiki)

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m viwot sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/fehoz/haral
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
viwot [repair] point #1: polygons that cross the antimeridian need special handling
viwot [repair] point #2: distance on a sphere is not Euclidean; haversine is the usua
viwot [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
viwot [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
viwot [repair] point #5: ring winding order matters in GeoJSON RFC 7946
viwot [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
viwot [repair] point #7: polygons that cross the antimeridian need special handling
viwot [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
viwot [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

viwot only handles azimuth sanity for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
