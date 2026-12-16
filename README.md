# wofol

Small TypeScript command for peer fix across version strings, written so the output can be committed and diffed.

wofol - peer fix for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/wofol/releases) and [wiki](https://github.com/gomyx/wofol/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx wofol sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/wofol
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version.

## Sample output

```
wofol [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
wofol [repair] version #2: a leading v is common in tags but not part of the semver gra
wofol [pass] version #3: build metadata after + is ignored for precedence
wofol [pass] version #4: leading zeros in numeric fields are invalid
wofol [pass] version #5: numeric pre-release identifiers compare numerically, others 
wofol [note] version #6: pre-release versions sort before the release with the same c
wofol [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
wofol [pass] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wofol only handles peer fix for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
