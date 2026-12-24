# 10-month moving average on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIxMC1tb250aCBtb3ZpbmcgYXZlcmFnZSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQovLyBMb25nIG9ubHkuIFRoZSBjbGFzc2ljIG1vbnRobHkgdGltaW5nIHJ1bGUgb24gZGFpbHkgYmFyczogaG9sZCB3aGlsZSB0aGUgY2xvc2UgaXMgYWJvdmUgaXRzIDIxMC1kYXkgYXZlcmFnZSwgb3RoZXJ3aXNlIHNpdCBpbiBjYXNoLgptYSA9IHRhLnNtYShjbG9zZSwgMjEwKQpwbG90KG1hLCBjb2xvciA9IGNvbG9yLm9yYW5nZSkKaWYgY2xvc2UgPiBtYQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBjbG9zZSA8IG1hCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-ten-month-sma)**: no account needed.

## Rules

Long only. The classic monthly timing rule on daily bars: hold while the close is above its 210-day average, otherwise sit in cash.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +93.8% |
| Buy and hold | +227.3% |
| Trades | 31 |
| Win rate | 29.03% |
| Profit factor | 3.367 |
| Max drawdown | 16.89% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [ten-month-sma.pine](ten-month-sma.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
