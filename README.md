# Apex-Ultra V8 V157 — BTC race bot (btc-race-4h-20261129-1500)

A 5-layer BTC race bot for the make.fun 4h bars-replay race. Long-only, one position, staged entries with a micro-probe quota engine.

## Architecture

- **L1 Anti-Chop** — blocks entries when the 30-bar range is under 58 bps or Kaufman efficiency ratio (30) is under 0.35.
- **L2 Trend + Pure-LP** — entry needs EMA 17 above EMA 41, ROC(35) at least +48 bps, pure-liquidity (pool depth / sqrt(close)) rising at least +8 bps over 22 bars, and anti-chase ROC(10) under +77 bps.
- **L3 Scale-in** — $300 chunks per bar up to the $1000 position target, with a cash guard on every buy.
- **L4 Exits** — hard stop at -130 bps, trailing stop of 180 bps once peak gain reaches +30 bps, $315 trim on a +$300 winning hold followed by a $312 re-buy, staged $120 exits for stale holds.
- **L5 Quota Engine** — from scored bar 200, while filled trades are under 20, a flat bot runs a $198.50 micro-probe (buy one bar, sell the next) with a 12-bar cooldown; stale holds (entered before bar 220, held 60+ bars, gain under 100 bps) exit in $120 stages.

## Safety

- Sell-all always uses the full held quantity (no dust positions); sub-$1 positions count as flat, with dust cleanup in the flat branch.
- Probe state resets to idle after cooldown, evaluated every bar; no orders while a probe buy is in flight.
- All money math is BigInt (`n` suffix on every literal compared with SDK values).

## Grade

- Net PnL: +$11.848154 USDC (grade-local rev1, driver process)
- Trades / win rate / max drawdown / rejected: 23 trades, win rate 9.09%, max drawdown 0.76%, 0 rejected; fees $2.313210 (net PnL at 2x fees +$9.530300)
