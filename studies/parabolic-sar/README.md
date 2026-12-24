# Parabolic SAR flip on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJQYXJhYm9saWMgU0FSIGZsaXAiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKLy8gTG9uZyBvbmx5LiBCdXkgd2hlbiB0aGUgUGFyYWJvbGljIFNBUiAoMC4wMiwgMC4wMiwgMC4yKSBkcm9wcyB1bmRlciBwcmljZSwgc2VsbCB3aGVuIGl0IGp1bXBzIGFib3ZlLgpzYXIgPSB0YS5zYXIoMC4wMiwgMC4wMiwgMC4yKQpwbG90KHNhciwgc3R5bGUgPSBwbG90LnN0eWxlX2NpcmNsZXMsIGNvbG9yID0gY2xvc2UgPiBzYXIgPyBjb2xvci5ncmVlbiA6IGNvbG9yLnJlZCkKaWYgY2xvc2UgPiBzYXIKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgY2xvc2UgPCBzYXIKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-parabolic-sar)**: no account needed.

## Rules

Long only. Buy when the Parabolic SAR (0.02, 0.02, 0.2) drops under price, sell when it jumps above.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +77.9% |
| Buy and hold | +227.3% |
| Trades | 132 |
| Win rate | 46.97% |
| Profit factor | 1.406 |
| Max drawdown | 23.91% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [parabolic-sar.pine](parabolic-sar.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
