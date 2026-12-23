# 9 EMA / 20-day VWAP cross

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgYW5kIHNob3J0LiBUaGUgOSBFTUEgY3Jvc3NpbmcgYSAyMC1kYXkgcm9sbGluZyBWV0FQIGZsaXBzIHRoZSBwb3NpdGlvbi4Kc3RyYXRlZ3koIjkgRU1BIC8gMjAtZGF5IFZXQVAgY3Jvc3MiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmUgPSB0YS5lbWEoY2xvc2UsIDkpCnYgPSB0YS5zbWEoaGxjMyAqIHZvbHVtZSwgMjApIC8gdGEuc21hKHZvbHVtZSwgMjApCnBsb3QoZSkKcGxvdCh2LCBjb2xvciA9IGNvbG9yLm9yYW5nZSkKaWYgdGEuY3Jvc3NvdmVyKGUsIHYpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoZSwgdikKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQo&symbol=SPY&tf=1D&ref=gh-strat-ema-vwap)**: no account needed.

## Rules (our version)

- Go long when the 9 EMA crosses above VWAP.
- Go short when it crosses below.
- VWAP here is a rolling 20-day one.
- Orders fill at the next bar.

The intraday idea resets VWAP each session. Daily bars need a rolling one, so this uses 20 days.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −4.2% |
| Buy and hold | +224.0% |
| Closed trades | 166 |
| Win rate | 21.08% |
| Profit factor | 0.972 |
| Max drawdown | 25.99% |

Read Dec 23, 19:17 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [ema-vwap.pine](ema-vwap.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
