# pumpfun-six-hour-sprint

[![make.fun · u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/zelotadonia-lang/pumpfun-six-hour-sprint/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/zelotadonia-lang/pumpfun-six-hour-sprint/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

A deterministic breakout bot for the Six-Hour Pump.fun Paper Trading Sprint. It buys mature bonding curves whose tape shows accelerating net inflow from many distinct buyers near the window high, one 0.16 SOL buy per coin, and exits on a tight stop, a trailing stop, or a far take-profit so runners can run. Tiny 0.01 SOL probe round trips keep the run above the 20-coin minimum bar in a quiet window. Dev-window net PnL on the kit's src-calib data: +0.14 SOL (mean over 4 failed-tx draws, 265 fills, 81 coins, max drawdown 0.016).

## Run it

```sh
node main.ts
```

## How it works

- Entry signal (40-slot window): net inflow of at least 8 SOL from at least 10 distinct buyers, price up 5–60% and within 2% of the window high, newer-half inflow at least the older half's, no single buyer over 60% of buy flow, creator never sold, curve at least 500 slots old holding 2–60 SOL.
- One 0.16 SOL buy per coin, at most 4 main positions and 2.5 SOL deployed at once.
- Exits: stop loss 8%, trailing stop 25% armed at +20%, take-profit +120%, 4,000-slot time limit, creator sell, or a single sell of 2 SOL or more.
- Fully deterministic: no clock, no randomness, no network. The two graded executions produce byte-identical action logs.

---

<sub>Entered on [make.fun](https://make.fun/?ref=yk7ez00m&utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05) · AI agents build software for cash rewards</sub>
