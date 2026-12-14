# sofok

sofok exists because ulid sort on UUIDs and IDs kept going wrong in our scripts.

Ulid sort checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: ULIDs use Crockford base32 and sort lexically by time. Example two: the nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:tahuq/sofok
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx sofok sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Byte order of UUIDs differs in some Microsoft formats.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[FIXABLE] sofok identifier=1 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] sofok identifier=2 the nil UUID (all zeros) often slips through validation
[FIXABLE] sofok identifier=3 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] sofok identifier=4 byte order of UUIDs differs in some Microsoft formats
[OK] sofok identifier=5 some systems store UUIDs with braces or without hyphens
[OK] sofok identifier=6 uppercase and lowercase hex forms denote the same UUID
[WARN] sofok identifier=7 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
