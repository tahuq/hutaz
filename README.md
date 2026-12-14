# hutaz

hutaz validates file paths for case collide and reports problems in a stable, sortable format.

Case collide checks for file paths (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

What goes wrong in practice: case-insensitive file systems make Readme.md and README.md collide; and separately, Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/tahuq/hutaz
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hutaz sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one.

## Example run

```
[WARN] hutaz path=1 case-insensitive file systems make Readme.md and README.md c
[OK] hutaz path=2 Unicode file names may be stored in NFC or NFD depending on 
[WARN] hutaz path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] hutaz path=4 path length limits differ between systems and APIs
[FIXABLE] hutaz path=5 symlinks can make two different paths point to one file
[OK] hutaz path=6 Windows accepts both slashes but some APIs only one
[OK] hutaz path=7 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] hutaz path=8 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] hutaz path=9 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
