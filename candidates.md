# Candidates — smallest log timing extractor

Metric: smallest compressed code among passing entries, so every variant was
measured raw, zlib-9 and gzip-9 (mtime=0), and run against the same case set
(basic sum, empty stdin, spaced values, `wait=50ms`/`took=5m` traps,
`took=ms`/`took=abcms`/dangling `ms`, CRLF + leading zeros, 100k lines).

| Variant | Raw | zlib | gzip | Cases | 100k lines |
|---|---:|---:|---:|---|---:|
| strict `findall(r'took=(\d+)ms')` | 73 | 76 | 88 | fail (spaced values) | 0.10s |
| **space-tolerant `findall(r'took= *(\d+) *ms')` (winner)** | **77** | **79** | **91** | **pass** | **0.11s** |
| space + negative `(-?\d+)` | 79 | 81 | 93 | pass | 0.11s |
| `\s*` instead of ` *` | 79 | 80 | 92 | pass | 0.14s |
| `from re import*` + bare `findall` | 80 | 80 | 92 | pass | 0.11s |
| walrus alias `(f:=re.findall)` | 82 | 82 | 94 | pass | 0.13s |
| `re.split(...)[1::2]` | 81 | 84 | 96 | pass | 0.12s |
| generator `sum(int(x) for x in ...)` | 83 | 84 | 96 | pass | 0.11s |
| bytes pattern + `open(0,'rb')` | 83 | 84 | 96 | pass | 0.10s |
| `sys.stdin.read()` instead of `open(0).read()` | 83 | 84 | 96 | pass | 0.10s |
| decimal `float` + `'%g'` formatting | 87 | 87 | 99 | pass small, fails huge (`4.995e+07`) | 0.11s |
| `eval('+'.join(...))` | 84 | 83 | 95 | fail (leading zeros) | 0.28s |
| no-regex `split('took=')` comprehension | 93 | 90 | 102 | fail (spaced/traps) | 0.10s |
| partition/split loop | 127 | 110 | 122 | fail (spaced/traps) | 13.76s |
| drop the `s` (`... *m`) — risky | 76 | 78 | 90 | fail (`took=5m` counted) | 0.13s |
| drop `took` (`= *(\d+) *ms`) — risky | 73 | 76 | 88 | fail (`wait=50ms` counted) | 0.17s |

## Why the winner

`import re;print(sum(map(int,re.findall(r'took= *(\d+) *ms',open(0).read()))))`

The strict 73-byte version was written and tested first; it returned `0` for
`took= 12 ms`. The revision to ` *` on both sides costs 4 raw / 3 zlib bytes
and defends the literal reading of the brief — the value between `took=` and
`ms` may be space-padded — while staying smaller compressed than every other
correct variant. Cheaper-looking shortcuts were rejected on correctness, not
size: dropping `took` counts other `=…ms` fields, dropping the `s` counts
`took=5m`, `eval` crashes on leading zeros, and `float`/`%g` mangles huge
totals. `\s*` was rejected because it also matches newlines, letting a value
span lines, for more bytes than ` *`.

## Edge-case decisions

- Multiple `took=…ms` per line: all count (`findall` over the whole input).
- Spaces: `took= 12 ms`, `took=12 ms`, `took= 12ms` all count.
- Values are non-negative integers; decimals (`took=12.5ms`), negatives
  (`took=-5ms`) and tabs add nothing — durations in ms logs are integral,
  and decimal support would force float formatting that breaks huge totals.
- `took=ms`, `took=abcms`, `ms` before any `took=`, dangling `took=9` with no
  `ms`, and other fields (`wait=50ms`) add nothing.
- Empty stdin prints `0`; no trailing newline and CRLF input both work.
- Leading zeros are fine (`took=0012ms` = 12); huge totals stay exact
  (arbitrary-precision `int`, verified past 10^19).
- Output is the total alone plus a newline.

## Verification

Differential-tested against a clear per-line reference scanner: 20 hand-picked
edge cases plus 300 randomized logs (mixed traps, spaced values, CRLF/no
trailing newline) — all byte-identical. 100,000 lines sum to `49950000` in
~0.11s, run twice with byte-identical output.
