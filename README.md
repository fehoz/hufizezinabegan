# jevix

jevix is a small TypeScript tool for crc scan on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

jevix: compact hash utility for crc scan (typescript)


## Links

- [Releases](https://github.com/fehoz/hufizezinabegan/releases) and [wiki](https://github.com/fehoz/hufizezinabegan/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the same file hashed in text mode on Windows can differ, and base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx jevix input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/hufizezinabegan
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
jevix: digest 1: warn - the same file hashed in text mode on Windows can differ
jevix: digest 2: warn - base64 and base64url encodings differ in two characters and 
jevix: digest 3: fix - line-ending conversion changes the hash of a text file
jevix: digest 4: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

jevix only handles crc scan for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
