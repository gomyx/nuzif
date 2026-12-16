# nuzif

I wrote nuzif after the third time punycode guard in URLs broke a release; it is one Python file.

nuzif - punycode guard for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about punycode guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/nuzif/releases) and [wiki](https://github.com/gomyx/nuzif/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m nuzif sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/nuzif
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
nuzif [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nuzif [note] URL #2: default ports (80, 443) are usually dropped in canonical for
nuzif [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
nuzif [pass] URL #4: query parameter order is not significant to most servers but
nuzif [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
nuzif [repair] URL #6: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
