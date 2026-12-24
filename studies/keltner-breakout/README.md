# Keltner channel breakout on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJLZWx0bmVyIGNoYW5uZWwgYnJlYWtvdXQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKLy8gTG9uZyBvbmx5LiBCdXkgb24gYSBjbG9zZSBhYm92ZSB0aGUgdXBwZXIgS2VsdG5lciBiYW5kICgyMCBFTUEsIDIgeCBBVFIgMTApLiBTZWxsIG9uIGEgY2xvc2UgYmVsb3cgdGhlIG1pZGRsZSBsaW5lLgpbbWlkLCB1cHBlciwgbG93ZXJdID0gdGEua2MoY2xvc2UsIDIwLCAyKQpwbG90KG1pZCwgY29sb3IgPSBjb2xvci5ncmF5KQpwbG90KHVwcGVyLCBjb2xvciA9IGNvbG9yLmdyZWVuKQppZiBjbG9zZSA-IHVwcGVyCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNsb3NlIDwgbWlkCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-study-keltner-breakout)**: no account needed.

## Rules

Long only. Buy on a close above the upper Keltner band (20 EMA, 2 x ATR 10). Sell on a close below the middle line.

Orders fill at the next bar's open. One position, the whole account.

## Results: QQQ, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +65.3% |
| Buy and hold | +466.9% |
| Trades | 47 |
| Win rate | 53.19% |
| Profit factor | 2.038 |
| Max drawdown | 10.48% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily QQQ bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [keltner-breakout.pine](keltner-breakout.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
