# 9/21 EMA cross

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IHRoZSA5LzIxIEVNQSBjcm9zcyB1cCwgc2VsbCB0aGUgY3Jvc3MgZG93bi4Kc3RyYXRlZ3koIjkvMjEgRU1BIGNyb3NzIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgpmYXN0ID0gdGEuZW1hKGNsb3NlLCA5KQpzbG93ID0gdGEuZW1hKGNsb3NlLCAyMSkKcGxvdChmYXN0LCBjb2xvciA9IGNvbG9yLmdyZWVuKQpwbG90KHNsb3csIGNvbG9yID0gY29sb3IucmVkKQppZiB0YS5jcm9zc292ZXIoZmFzdCwgc2xvdykKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihmYXN0LCBzbG93KQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-ema-9-21)**: no account needed.

## Rules (our version)

- Buy when the 9 EMA crosses above the 21.
- Sell when it crosses back below.
- Long only.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | +107.2% |
| Buy and hold | +224.1% |
| Closed trades | 43 |
| Win rate | 46.51% |
| Profit factor | 2.545 |
| Max drawdown | 15.59% |

Read Dec 23, 19:19 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [ema-9-21.pine](ema-9-21.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
