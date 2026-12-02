# stocks-race-24h-bot

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Dikac17/stocks-race-24h-bot/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Dikac17/stocks-race-24h-bot/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Trend-following bot for tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) on Solana. It resamples 1-minute bars into 5-minute bars for timing and 15-minute bars for trend, enters a 25%-of-equity core position only when fast/slow EMAs agree on both horizons with a 15-minute gap above the ~42 bps round-trip cost, filters out flat assets, and exits the core when the 15-minute trend itself is lost or on a 150 bps trailing stop — a 5-minute reversal alone does not exit a core position. A second layer of small 1% scout probes on 5-minute EMA cross-ups (8 bps gap on NVDAX/TSLAX, 12 bps elsewhere) keeps the bot trading through the plateaus between big trends; a scout that earns the core signal is topped up to 25%. One position slot per asset, with a cooldown after every exit.

## Run it

```sh
node main.ts
```

Grade locally with `node cli/makefun.mjs grade-local --kit <kit-dir> --bot <repo-dir> --driver process` from inside the unpacked kit.

---
<sub>Entered on [make.fun](https://make.fun/?ref=1xzg4p72&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
