# Supertrend flip on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTdXBlcnRyZW5kIGZsaXAiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKLy8gTG9uZyBvbmx5LiBCdXkgd2hlbiB0aGUgU3VwZXJ0cmVuZCAoMTAsIDMpIHR1cm5zIHVwLCBzZWxsIHdoZW4gaXQgdHVybnMgZG93bi4KW3N0LCBkaXJdID0gdGEuc3VwZXJ0cmVuZCgzLCAxMCkKcGxvdChzdCwgY29sb3IgPSBkaXIgPCAwID8gY29sb3IuZ3JlZW4gOiBjb2xvci5yZWQpCmlmIHRhLmNoYW5nZShkaXIpIDwgMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jaGFuZ2UoZGlyKSA-IDAKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-supertrend)**: no account needed.

## Rules

Long only. Buy when the Supertrend (10, 3) turns up, sell when it turns down.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +76.9% |
| Buy and hold | +227.2% |
| Trades | 47 |
| Win rate | 44.68% |
| Profit factor | 1.921 |
| Max drawdown | 14.97% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [supertrend.pine](supertrend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
