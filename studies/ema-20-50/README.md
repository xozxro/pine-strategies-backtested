# 20/50 EMA cross on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIyMC81MCBFTUEgY3Jvc3MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKLy8gTG9uZyBvbmx5LiBCdXkgd2hlbiB0aGUgMjAgRU1BIGNyb3NzZXMgYWJvdmUgdGhlIDUwIEVNQSwgc2VsbCB3aGVuIGl0IGNyb3NzZXMgYmFjayBiZWxvdy4KZmFzdCA9IHRhLmVtYShjbG9zZSwgMjApCnNsb3cgPSB0YS5lbWEoY2xvc2UsIDUwKQpwbG90KGZhc3QsIGNvbG9yID0gY29sb3IuZ3JlZW4pCnBsb3Qoc2xvdywgY29sb3IgPSBjb2xvci5yZWQpCmlmIHRhLmNyb3Nzb3ZlcihmYXN0LCBzbG93KQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKGZhc3QsIHNsb3cpCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-ema-20-50)**: no account needed.

## Rules

Long only. Buy when the 20 EMA crosses above the 50 EMA, sell when it crosses back below.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +78.8% |
| Buy and hold | +227.4% |
| Trades | 17 |
| Win rate | 52.94% |
| Profit factor | 3.609 |
| Max drawdown | 20.02% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.
The tester flags this result: only 17 closed trades, too few to trust.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [ema-20-50.pine](ema-20-50.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
