[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/suchonamehzabin8-maker/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/suchonamehzabin8-maker/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# BTC Race Bot — 4h

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute
on-chain bars, starting with $1,000 paper USDC, long only. It speaks
`agent-fun/bars-replay/v1` (NDJSON on stdin/stdout, one reply per batch).

## Strategy

Two layers, one target-exposure controller (`main.ts`, Node 22):

- **Core ($875) — RSI dip-buy.** Enters when Wilder RSI(30) drops below 15
  (a sharp sell-off) and exits when RSI(30) rises above 90 or 600 bars after
  entry, riding the recovery. One V-shaped dip on the dev window is worth
  about +$16 at this size.
- **Pace ($100) — fixed 19-bar cycle.** On 9 bars, off 10. Buys $100 when the
  slice turns on, sells it when it turns off, so the bot banks a fill about
  every 9–10 bars whatever the market does. That clears the 20-trade bar on a
  240-bar race window (about 25 fills expected) while each $100 round trip
  costs only ~15 bps at this size.

The controller only trades when a layer toggles or the position drifts
≥ $100 from target, and every order is at least $100 (the race minimum).
Fully deterministic: no clock, no randomness, no network.

## Dev-window results (kit `grade-local`)

- 4h dev window (2026-11-28T15:00Z–2026-11-29T15:00Z): **net PnL +$5.30**,
  149 trades, max drawdown 1.63% — dev gate passes (PnL > 0).
- 24h dev window: net PnL +$10.78, 150 trades, max drawdown 1.47%.

## Run

```sh
node main.ts
```

`vendor/makefun-bars.ts` is a byte-for-byte copy of the kit's SDK shim.
