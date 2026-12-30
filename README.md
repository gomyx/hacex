# vopom

vopom grew out of a script I kept copying between projects to handle unused scan in environment files.

vopom: compact env utility for unused scan (typescript)


## Links

- [Releases](https://github.com/gomyx/hacex/releases) and [wiki](https://github.com/gomyx/hacex/wiki)

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that secrets end up in .env files that get committed.

## Usage

```sh
npx vopom input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:gomyx/hacex
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific.

## Example report

```
vopom: variable 1: ok - export prefixes are accepted by some loaders and not others
vopom: variable 2: ok - secrets end up in .env files that get committed
vopom: variable 3: ok - multi-line values need quotes and are often mishandled
vopom: variable 4: warn - duplicate keys silently override earlier ones
vopom: variable 5: ok - .env files have no single standard for quoting or escaping
vopom: variable 6: warn - variable expansion like ${VAR} is loader-specific
vopom: variable 7: ok - export prefixes are accepted by some loaders and not others
vopom: variable 8: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

vopom only handles unused scan for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
