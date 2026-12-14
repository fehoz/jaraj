# jaraj

jaraj checks JSON documents for ndjson lint problems and prints a short, stable report you can diff in CI.

jaraj: compact json utility for ndjson lint (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/jaraj/releases)
- [Wiki](https://github.com/fehoz/jaraj/wiki)

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/jaraj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jaraj input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
jaraj: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
jaraj: document 2: warn - duplicate object keys are legal per RFC 8259 but most parser
jaraj: document 3: fix - deeply nested arrays can exhaust a recursive parser's stack
jaraj: document 4: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.
