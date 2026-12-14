# qajol

Use qajol when you want rational parse on image metadata to fail loudly in CI instead of quietly in production.

Rational parse checks for image metadata (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/qajol/releases)
- [Wiki](https://github.com/tahuq/qajol/wiki)

## Quick start

```sh
python -m qajol sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that XMP and IPTC can hold conflicting values for the same field.

## Setup

```sh
pip install git+https://github.com/tahuq/qajol
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- Metadata can leak location and device details when images are shared.
- Resizing tools often drop metadata silently.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently.

## Example run

```
[WARN] qajol tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] qajol tag=2 XMP and IPTC can hold conflicting values for the same field
[WARN] qajol tag=3 EXIF orientation means stored pixels may be rotated relative
[OK] qajol tag=4 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- No release yet.
