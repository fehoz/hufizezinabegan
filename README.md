# suxit

Use suxit when you want perm diff on archives to fail loudly in CI instead of quietly in production.

Perm diff checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/hufizezinabegan/releases) and [wiki](https://github.com/fehoz/hufizezinabegan/wiki)

## Quick start

```sh
python -m suxit sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/fehoz/hufizezinabegan
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.
- A small archive can expand to a huge size (decompression bombs).

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] suxit entry=1 entries with ../ in the name can write outside the target di
[OK] suxit entry=2 the central directory at the end of a zip is the authoritati
[FIXABLE] suxit entry=3 timestamps in zip have two-second resolution and no time zon
[OK] suxit entry=4 tar stores Unix permissions and owners that zip usually does
[WARN] suxit entry=5 a small archive can expand to a huge size (decompression bom
[FIXABLE] suxit entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

suxit only handles perm diff for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
