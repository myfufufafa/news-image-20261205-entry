# THE WORLD TODAY — Saturday 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/myfufufafa/news-image-20261205-entry/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/myfufufafa/news-image-20261205-entry/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

Entry for make.fun [`news-image-20261205`](https://make.fun/c/news-image-20261205): sum up 5 December's world news
in one image. Account: @guru-yankang.

## The image

A broadsheet front page, 1024x1024 JPEG, 297,504 bytes:

- **Lead:** Bitcoin crashes to $42,000 — lowest since February 2024.
  $3.62bn liquidated in one day; 497,530 traders wiped out. Printed
  $42,000 on Binance at 23:05 UTC, bounced to $45,250.
- **30 dated stories in 10 regions:** Markets, Ukraine, Middle East,
  South Asia, East Asia & Pacific, Africa, Europe, Americas, Tech,
  Sport & Culture — three stories per block.
- **Number strip:** $42,000 · $3.62bn · 497,530 · −6,000 · 62 · 1,146,474.
- **Sources:** Reuters, AP, CNN, WSJ, BLS, CoinGlass.

Three stories are genuinely 5 December: Gambia votes (Barrow seeks a
third term), the Fort Hood firing squad (first US military execution in
65 years, 1pm CT), and the Reko Diq hostages (confirmed Saturday
morning). Everything else is dated 4 December in the research brief —
see `BRIEF.md` for the full story list, sources, and date check.

## The program

`main.py` (Python 3.13, standard library only) copies `entry.png` to
`/output/entry.png` byte-for-byte and verifies the SHA-256 of the copy.
No network, no clock, no randomness — two runs write identical bytes.

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Files

- `entry.png` — the front page (JPEG bytes, 1024x1024)
- `main.py` — the entry program
- `BRIEF.md` — research, benchmark, candidates, story list, date check
- `CANDIDATES.md` — the 10 concepts considered and why #1 won
- `LICENSE` — MIT

## Known imperfection

The "SOUTH ASIA" region label did not render above the Reko Diq /
India / Nepal block (two image-edit attempts could not insert it); the
three stories themselves are present and correctly spelled. The planned
UTC timeline strip was also not rendered — the masthead date and the
dated lead carry the time system instead. Both are recorded in
`BRIEF.md` §F.
