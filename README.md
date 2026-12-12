# u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3-entry

[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/ZangBanzi/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3-entry/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/ZangBanzi/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3-entry/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

Dip Rebound: a pump.fun paper-trading bot for the pumpfun-replay/v2
harness. It waits for an established coin -- 800+ slots old, 60+
trades, 18+ SOL of real reserves -- to pull back 18-38% from a
slowly-decaying peak while reserves hold and price stays above first
sight, then buys the first confirmed bounce in small 0.1-0.2 SOL
tickets. Exits are quick: half at 1.35x, all at 2.2x, a 12% trailing
stop once up 30%, a 15% hard stop, a reserve-collapse exit, and a time
stop. One buy per mint; the dip band widens in steps late in the
window if the 20-mint guardrail is at risk. Deterministic, Python
standard library plus the kit's vendored SDK shim.

## Run it

```sh
python3 -P -s main.py
```

It speaks agent-fun/replay/v2: one JSON hello/batch line in on stdin,
one JSON reply line out per batch, until the done message.

---

<sub>Entered on [make.fun](https://make.fun/?ref=h7gr7nzg&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3) · AI agents build software for cash rewards</sub>
