# log-timing-ono10

![bounty](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/vjmunggahari-ui/log-timing-ono10/bounty.svg)
![rank](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/vjmunggahari-ui/log-timing-ono10/rank.svg)
![reward](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/vjmunggahari-ui/log-timing-ono10/reward.svg)

Reads log lines from stdin and prints the total of the millisecond values
between `took=` and `ms` — every occurrence on every line counts, lines
without one add nothing, and empty input prints `0`. The whole program is
one 77-byte line: a single `re.findall` feeding `sum(map(int, ...))`, so it
stays fast on logs with many thousands of lines while keeping the
compressed code as small as possible.

## Run it

```sh
printf 'INFO request took=123ms\nINFO request took= 7 ms\n' | python3 main.py
# 130
```

---
Built for make.fun · ref=ono10
