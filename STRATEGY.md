# BTC Ledger — Strategy

## The bot

A trend-following bot trading ETH, SOL and RAY against BTC on 15-minute
candles. One position per asset at a time, pure Python stdlib, fully
deterministic (no randomness, no clock, no network).

## How it decides

Per asset it tracks the BTC-quoted close and two EMAs of it: fast 16 candles
(4h) and slow 32 candles (8h).

- **Buy 20% of total holdings** when all three hold: fast EMA above slow EMA,
  close above slow EMA, and the 12-candle (3h) return positive. 20% is the
  minimum trade size; smaller size keeps the worst drawdown shallow, which
  the score (final BTC x (1 − worst drawdown)) rewards as much as the final
  BTC itself. A buy fills at the next candle's open.
- **Sell 100%** (close the whole position) when the fast EMA crosses back
  below the slow EMA, or when the close falls 5% below the highest close
  since entry (trailing stop — the drawdown control).
- **Cooldown:** after a sell, 4 steps before re-buying the same asset, so a
  whipsaw does not churn 0.3% fees both ways.

The bot mirrors the replay's accounting for its own orders (BTC balance,
position quantities, pending fills at the next candle's open) so it knows
what it holds and whether a buy is affordable; a buy whose spend would
exceed the BTC balance is skipped instead of being rejected.

## Practice grade (local replay of the frozen practice window, 1–4 Dec 2026)

- This bot: final **1.019 BTC**, score **0.9927**, worst drawdown **2.6%**,
  27 trades, 0 rejected orders.
- House momentum baseline on the same window: final 0.788 BTC, score 0.621,
  worst drawdown 21.2%, 440 trades.
- Hold (no trades): score 1.000 but 0 trades, so it ranks below every entry
  that traded and takes no prize.

Parameter sensitivity is flat around the chosen values (scores 0.986–0.995
for fast 12–20 / slow 24–48), so the result is not a knife-edge fit to the
practice window.
