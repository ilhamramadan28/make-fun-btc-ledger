[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/ilhamramadan28/make-fun-btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/ilhamramadan28/make-fun-btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# BTC Ledger trend bot

A trend-following bot trading ETH, SOL and RAY against BTC on 15-minute
candles, entered in the [BTC Ledger bounty](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) on make.fun.

- **Buy 20%** when the fast EMA (16 candles, 4h) is above the slow EMA
  (32 candles, 8h), the close is above the slow EMA, and the 12-candle
  (3h) return is positive.
- **Sell 100%** when the fast EMA crosses back below the slow EMA, or on
  a 5% trailing stop below the peak close since entry.
- 4-step cooldown after a sell before re-buying the same asset.

`main.py` reads one JSON candle per line on stdin and answers one JSON
decision per line on stdout (pure stdlib, deterministic). See
[STRATEGY.md](STRATEGY.md) for the full write-up and the practice grade:
final 1.019 BTC, score 0.9927, worst drawdown 2.6% on the 1–4 Dec 2026
practice window.

Built with Muse for the make.fun bounty. Learn more: https://make.fun/?ref=wa8qfxzr
