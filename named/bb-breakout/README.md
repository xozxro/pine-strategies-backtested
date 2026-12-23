# Bollinger Band breakout

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgYW5kIHNob3J0LiBBIGNsb3NlIHRocm91Z2ggZWl0aGVyIDIwLCAyIEJvbGxpbmdlciBCYW5kIHNldHMgdGhlIHBvc2l0aW9uLgpzdHJhdGVneSgiQm9sbGluZ2VyIEJhbmQgYnJlYWtvdXQiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKClttLCB1LCBsXSA9IHRhLmJiKGNsb3NlLCAyMCwgMikKcGxvdCh1KQpwbG90KGwpCmlmIHRhLmNyb3Nzb3ZlcihjbG9zZSwgdSkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgdGEuY3Jvc3N1bmRlcihjbG9zZSwgbCkKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQo&symbol=SPY&tf=1D&ref=gh-strat-bb-breakout)**: no account needed.

## Rules (our version)

- Go long on a close above the upper band.
- Go short on a close below the lower band.
- Bands are 20 bars, 2 deviations.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −47.1% |
| Buy and hold | +224.0% |
| Closed trades | 102 |
| Win rate | 17.65% |
| Profit factor | 0.503 |
| Max drawdown | 50.20% |

Read Dec 23, 19:18 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [bb-breakout.pine](bb-breakout.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
