# ADX and DI trend on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJBRFggYW5kIERJIHRyZW5kIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCi8vIExvbmcgb25seS4gQnV5IHdoZW4gK0RJIGNyb3NzZXMgb3ZlciAtREkgd2hpbGUgQURYICgxNCkgaXMgb3ZlciAyMC4gU2VsbCB3aGVuICtESSBjcm9zc2VzIGJhY2sgdW5kZXIgLURJLgpbZGlQbHVzLCBkaU1pbnVzLCBhZHhdID0gdGEuZG1pKDE0LCAxNCkKaWYgdGEuY3Jvc3NvdmVyKGRpUGx1cywgZGlNaW51cykgYW5kIGFkeCA-IDIwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoZGlQbHVzLCBkaU1pbnVzKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-adx-di-trend)**: no account needed.

## Rules

Long only. Buy when +DI crosses over -DI while ADX (14) is over 20. Sell when +DI crosses back under -DI.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +35.8% |
| Buy and hold | +227.3% |
| Trades | 41 |
| Win rate | 43.90% |
| Profit factor | 2.314 |
| Max drawdown | 8.87% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [adx-di-trend.pine](adx-di-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
