# Heikin Ashi color change on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJIZWlraW4gQXNoaSBjb2xvciBjaGFuZ2UiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKLy8gTG9uZyBvbmx5LiBCdXkgd2hlbiB0aGUgSGVpa2luIEFzaGkgY2FuZGxlIHR1cm5zIGdyZWVuIGFmdGVyIGEgcmVkIG9uZSwgc2VsbCB3aGVuIGl0IHR1cm5zIHJlZC4KaGFDbG9zZSA9IChvcGVuICsgaGlnaCArIGxvdyArIGNsb3NlKSAvIDQKdmFyIGZsb2F0IGhhT3BlbiA9IG5hCmhhT3BlbiA6PSBuYShoYU9wZW5bMV0pID8gKG9wZW4gKyBjbG9zZSkgLyAyIDogKGhhT3BlblsxXSArIGhhQ2xvc2VbMV0pIC8gMgpncmVlbiA9IGhhQ2xvc2UgPiBoYU9wZW4KaWYgZ3JlZW4gYW5kIG5vdCBncmVlblsxXQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBub3QgZ3JlZW4gYW5kIGdyZWVuWzFdCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-heikin-ashi-trend)**: no account needed.

## Rules

Long only. Buy when the Heikin Ashi candle turns green after a red one, sell when it turns red.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +12.8% |
| Buy and hold | +227.3% |
| Trades | 347 |
| Win rate | 41.50% |
| Profit factor | 1.039 |
| Max drawdown | 30.11% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [heikin-ashi-trend.pine](heikin-ashi-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
