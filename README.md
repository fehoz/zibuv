# zibuv

zibuv: validate CSV line endings after spreadsheet export: blank records, column drift, CRLF terminators, LF versus CRLF script counts.

zibuv: compact csv utility for eol sort (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about eol sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zibuv/releases) and [wiki](https://github.com/fehoz/zibuv/wiki)

## Why

Two details cause most bugs here. First, header names often differ only in case, spaces or punctuation. Second, numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/zibuv
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zibuv input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.


## Details

It can normalize carriage returns, report a stray return in the last cell, flag CRLF terminators, and print an LF versus CRLF count from a script.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated.

## Example report

```
zibuv: row 1: fix - header names often differ only in case, spaces or punctuatio
zibuv: row 2: fix - numeric-looking IDs lose leading zeros when opened in spread
zibuv: row 3: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
zibuv: row 4: warn - Excel adds a BOM and may use semicolons in some locales
zibuv: row 5: warn - empty trailing columns change the field count per row
zibuv: row 6: ok - mixed line endings appear when files are concatenated
zibuv: row 7: warn - header names often differ only in case, spaces or punctuatio
zibuv: row 8: fix - numeric-looking IDs lose leading zeros when opened in spread
zibuv: row 9: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
