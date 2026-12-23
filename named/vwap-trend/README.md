# 20-day VWAP trend

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgYWJvdmUgYSAyMC1kYXkgcm9sbGluZyBWV0FQLCBzaG9ydCBiZWxvdyBpdC4Kc3RyYXRlZ3koIjIwLWRheSBWV0FQIHRyZW5kIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCgp2ID0gdGEuc21hKGhsYzMgKiB2b2x1bWUsIDIwKSAvIHRhLnNtYSh2b2x1bWUsIDIwKQpwbG90KHYsIGNvbG9yID0gY29sb3Iub3JhbmdlKQppZiBjbG9zZSA-IHYgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPD0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBjbG9zZSA8IHYgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPj0gMAogICAgc3RyYXRlZ3kuZW50cnkoIlNob3J0Iiwgc3RyYXRlZ3kuc2hvcnQpCg&symbol=QQQ&tf=1D&ref=gh-strat-vwap-trend)**: no account needed.

## Rules (our version)

- Long while the close is above VWAP.
- Short while it is below.
- VWAP here is a rolling 20-day one.
- Orders fill at the next bar.

The intraday idea resets VWAP each session. Daily bars need a rolling one, so this uses 20 days.

## Tested on QQQ, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −28.3% |
| Buy and hold | +460.3% |
| Closed trades | 406 |
| Win rate | 20.20% |
| Profit factor | 0.901 |
| Max drawdown | 38.84% |

Read Dec 23, 19:12 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [vwap-trend.pine](vwap-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
