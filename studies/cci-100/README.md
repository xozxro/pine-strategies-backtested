# CCI 100 trend on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJDQ0kgMTAwIHRyZW5kIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCi8vIExvbmcgb25seS4gQnV5IHdoZW4gdGhlIDIwLXBlcmlvZCBDQ0kgY3Jvc3NlcyB1cCB0aHJvdWdoICsxMDAuIFNlbGwgd2hlbiBpdCBmYWxscyBiYWNrIHVuZGVyIDAuCmNjaSA9IHRhLmNjaShjbG9zZSwgMjApCmlmIHRhLmNyb3Nzb3ZlcihjY2ksIDEwMCkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihjY2ksIDApCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-study-cci-100)**: no account needed.

## Rules

Long only. Buy when the 20-period CCI crosses up through +100. Sell when it falls back under 0.

Orders fill at the next bar's open. One position, the whole account.

## Results: QQQ, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +137.5% |
| Buy and hold | +467.1% |
| Trades | 78 |
| Win rate | 42.31% |
| Profit factor | 2.081 |
| Max drawdown | 15.58% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily QQQ bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [cci-100.pine](cci-100.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
