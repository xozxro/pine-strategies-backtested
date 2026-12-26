# On-balance volume trend: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm9idiA9IHRhLmN1bShtYXRoLnNpZ24obnoodGEuY2hhbmdlKGNsb3NlKSkpICogdm9sdW1lKQpzaWcgPSB0YS5lbWEob2J2LCAyMCkKaWYgdGEuY3Jvc3NvdmVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-obv-trend)**

## Rules

- OBV adds volume on up days, subtracts it on down days.
- Buy when it crosses above its 20-bar EMA.
- Sell when it crosses below.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Dec 28, 2016 to Dec 24, 2026.
BTC: Jul 5, 2021 to Dec 26, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Tester drawdown | Worst fall, daily closes | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +52.0% | +226.7% | 202 | 39.11% | 1.329 | 26.53% | 27.80% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm9idiA9IHRhLmN1bShtYXRoLnNpZ24obnoodGEuY2hhbmdlKGNsb3NlKSkpICogdm9sdW1lKQpzaWcgPSB0YS5lbWEob2J2LCAyMCkKaWYgdGEuY3Jvc3NvdmVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-obv-trend) |
| QQQ | +174.2% | +462.4% | 215 | 36.74% | 1.588 | 19.72% | 20.65% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm9idiA9IHRhLmN1bShtYXRoLnNpZ24obnoodGEuY2hhbmdlKGNsb3NlKSkpICogdm9sdW1lKQpzaWcgPSB0YS5lbWEob2J2LCAyMCkKaWYgdGEuY3Jvc3NvdmVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-strat-obv-trend) |
| IWM | −2.3% | +95.8% | 257 | 31.13% | 0.989 | 47.14% | 47.60% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm9idiA9IHRhLmN1bShtYXRoLnNpZ24obnoodGEuY2hhbmdlKGNsb3NlKSkpICogdm9sdW1lKQpzaWcgPSB0YS5lbWEob2J2LCAyMCkKaWYgdGEuY3Jvc3NvdmVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=IWM&tf=1D&ref=gh-strat-obv-trend) |
| GLD | +29.6% | +206.7% | 225 | 30.67% | 1.196 | 32.80% | 36.37% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm9idiA9IHRhLmN1bShtYXRoLnNpZ24obnoodGEuY2hhbmdlKGNsb3NlKSkpICogdm9sdW1lKQpzaWcgPSB0YS5lbWEob2J2LCAyMCkKaWYgdGEuY3Jvc3NvdmVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=GLD&tf=1D&ref=gh-strat-obv-trend) |
| BTC | +47.8% | +41.5% | 189 | 17.46% | 1.155 | 44.60% | 50.52% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gT24tYmFsYW5jZSB2b2x1bWUgY3Jvc3NpbmcgaXRzIG93biAyMC1iYXIgRU1BLgpzdHJhdGVneSgiT24tYmFsYW5jZSB2b2x1bWUgdHJlbmQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm9idiA9IHRhLmN1bShtYXRoLnNpZ24obnoodGEuY2hhbmdlKGNsb3NlKSkpICogdm9sdW1lKQpzaWcgPSB0YS5lbWEob2J2LCAyMCkKaWYgdGEuY3Jvc3NvdmVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiB0YS5jcm9zc3VuZGVyKG9idiwgc2lnKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=BTC&tf=1D&ref=gh-strat-obv-trend) |

Read Dec 26, 01:15 to 01:19 UTC.
BTC's last bar was still open. Stock and GLD bars had closed.
Tester drawdown runs from the closed-trade peak.
Worst fall marks open positions daily.
Return counts any open trade.
Trades, win rate and profit factor count closed trades only.
The tester counts margin-call trims as trades, which lowers the win rate.

Hypothetical results.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily, from Sidechair's own market data.
- Taxes are left out.

Source: [obv-trend.pine](obv-trend.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
