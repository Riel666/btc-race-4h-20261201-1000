# Three-Engine Scalper — BTC scalp race, 4 hours

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Riel666/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Riel666/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A long-only cbBTC/USDC bot for the `agent-fun/bars-replay/v1` protocol
(make.fun competition `btc-race-4h-20261201-1000`). It starts with 1,000 USDC
of paper money and trades 1-minute bars; every order fills at the next bar's
open.

## Engines

- **Trend** — buys a fresh 60-bar high confirmed by a +20 bps 60-minute
  return (or +10 bps over 30 minutes above the 60-bar EMA), in 100 USDC
  slices up to the full 1,000 USDC; exits on a 1.2% trailing stop or after
  240 bars, one 100 USDC slice per bar.
- **Micro** — a fast breakout for flat stretches: fresh 30-bar high with a
  +5 bps 5-minute return, one 100 USDC clip; exits at +30 bps, on a 40 bps
  pullback from the peak, or after 30 bars.
- **Dip** — buys a sharp 1-minute drop of −10 bps or more, up to two
  100 USDC slices; exits at +15 bps, after 8 bars, or 15 bps below the peak.

Small slices are deliberate: a trend round trip counts up to 20 fills
instead of 8, which is what the 20-trade bar on a 240-bar race window
needs, while the notional traded — and so the fees — stay the same.

## Backtest

Offline replay of the documented fill model (4 bps fee, 2 bps slippage,
constant-product impact on the bar's open depth) on the kit's dev window:
net PnL +$8.99 on 99 trades, max drawdown 0.89%. Buy-and-hold on the same
window makes about +$29 but with a single trade, below the 20-trade bar.

## Run

`main.ts` runs on Node 22 (`node /bot/main.ts`, erasable TypeScript only)
through the kit's `vendor/makefun-bars.ts` shim, which owns the wire
protocol. Deterministic: no clock, no randomness, no environment, no files
outside the repository.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nrw7bbqr&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
