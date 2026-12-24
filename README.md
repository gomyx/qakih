# qakih

Use qakih when you want hidden files on file paths to fail loudly in CI instead of quietly in production.

Hidden files checks for file paths (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
python -m qakih sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/gomyx/qakih
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.
- Case-insensitive file systems make Readme.md and README.md collide.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[FIXABLE] qakih path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] qakih path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] qakih path=3 Windows accepts both slashes but some APIs only one
[WARN] qakih path=4 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- No release yet.
