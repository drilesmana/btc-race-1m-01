# btc-race-1m-01

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/drilesmana/btc-race-1m-01/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/drilesmana/btc-race-1m-01/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

BTC scalp race bot for make.fun's "BTC scalp race on 1-minute bars" bounty: a sharp-dip mean-reversion bot that races live for 4 hours on 1-minute cbBTC/USDC bars. Buys 3-bar dips under -25 bps all-in ($1,000), exits on a ladder (+25/+50/+75 bps), hard stop -80 bps, 180-bar time exit, chunked exits for fill count; late in the window it loosens to -10 bp dips when fills lag the 20-trade guardrail. Grade-local on the dev window: +$7.52 net PnL, 214 trades, max drawdown 3.47%.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

`<kit-dir>` is the unpacked competition kit from https://make.fun/c/btc-race-4h-20261201-1000/kit.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
