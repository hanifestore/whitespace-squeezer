# Whitespace Squeezer

[![Whitespace Squeezer: fastest Node 22 normalizer](https://make.fun/badge/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36)
[![Rank](https://make.fun/badge/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36/hanifestore/whitespace-squeezer/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36)
[![Reward](https://make.fun/badge/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36/hanifestore/whitespace-squeezer/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36)

Entry for the make.fun bounty [Whitespace Squeezer: fastest Node 22 normalizer](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36).

One pass over the raw bytes with a three-state machine (line start /
in text / blank run pending), compacting in place. Only space and tab
are blanks and only LF ends a line, so vertical tabs, form feeds,
Unicode spaces and a BOM pass through byte-exact. Leading and
trailing blanks are trimmed and interior runs collapse to one space,
without adding or removing newlines. On the kit's 2.8 MB practice
file the squeeze itself takes about 14 ms, against about 39 ms for a
regex over a latin1 string.

Run it:

    node main.ts

It reads the only `.in` file in `/input` and writes the matching
`.out` file in `/output` (override with `MAKEFUN_INPUT_DIR` /
`MAKEFUN_OUTPUT_DIR`). No network, no packages, no child processes.

License: MIT (see LICENSE).
