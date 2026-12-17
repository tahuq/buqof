# buqof

A tiny Python checker: central count for archives, readable in one sitting.

Central count checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about central count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/buqof/releases) and [wiki](https://github.com/tahuq/buqof/wiki)

## Quick start

```sh
python -m buqof sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: ZIP file names have no fixed encoding unless the UTF-8 flag is set. Example two: a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/tahuq/buqof
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.
- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[FIXABLE] buqof entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] buqof entry=2 a small archive can expand to a huge size (decompression bom
[OK] buqof entry=3 entries with ../ in the name can write outside the target di
[WARN] buqof entry=4 the central directory at the end of a zip is the authoritati
[WARN] buqof entry=5 timestamps in zip have two-second resolution and no time zon
[FIXABLE] buqof entry=6 tar stores Unix permissions and owners that zip usually does
[FIXABLE] buqof entry=7 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] buqof entry=8 a small archive can expand to a huge size (decompression bom
[OK] buqof entry=9 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
