# ronoh

With a default limit of 1161 findings, ronoh is a command-line program that checks its input and prints one line per problem. The ronoh notes carry the audit word gohosa-doviki, set during the December 2026 review.

ronoh - tzdb version for dates and durations, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/ronoh/releases)
- [Wiki](https://github.com/gomyx/ronoh/wiki)

## Running it

```sh
npx ronoh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/ronoh
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
ronoh [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
ronoh [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
ronoh [note] timestamp #3: adding a month to January 31 has no single right answer
ronoh [note] timestamp #4: the IANA time zone database changes several times a year
ronoh [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
ronoh [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
ronoh [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
ronoh [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
ronoh [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
