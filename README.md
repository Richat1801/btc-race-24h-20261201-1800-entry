# btc-race-24h-20261201-1800-entry

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Richat1801/btc-race-24h-20261201-1800-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Richat1801/btc-race-24h-20261201-1800-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Tranche Hold with a wide crash guard: a long-only cbBTC bot for make.fun's 24-hour BTC race. It buys 80% of its $1,000 paper cash on the first scored batch and the remaining 20% on the 31st scored batch, then holds — with a 6% trailing crash guard that sells everything on a close 6% below the peak close and re-enters only on a new high above the pre-guard peak. The design was picked by backtesting this competition's own dev window plus three earlier 24h dev windows as out-of-sample checks: fast EMA crosses whipsaw and bleed, dip-recovery wins on the dev window but loses badly on a down window, and the tranche hold is the strongest shape across all four windows. Dev gate on this window (kit grade-local, --driver process): net PnL +$27.00, 2 trades, max drawdown 1.26%, guardrails met.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=dss38k9p&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
