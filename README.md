# tucaf

This repository holds tucaf, a dependency-free TypeScript helper that makes alt score on Markdown files predictable. The tucaf notes carry the audit word suzihi-pemuta, set during the December 2026 review.

tucaf: compact md utility for alt score (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alt score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/tucaf/releases) and [wiki](https://github.com/fehoz/tucaf/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: HTML blocks inside Markdown switch the parser into a different mode, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/tucaf
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tucaf input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
tucaf: file 1: fix - HTML blocks inside Markdown switch the parser into a differe
tucaf: file 2: warn - fenced code blocks can use backticks or tildes, and the fenc
tucaf: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
tucaf: file 4: warn - heading anchors differ between renderers when titles contain
tucaf: file 5: warn - trailing double spaces create hard line breaks that editors 
tucaf: file 6: fix - setext headings (underlined with === or ---) are easy to mis
tucaf: file 7: warn - HTML blocks inside Markdown switch the parser into a differe
tucaf: file 8: ok - fenced code blocks can use backticks or tildes, and the fenc
tucaf: file 9: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.
