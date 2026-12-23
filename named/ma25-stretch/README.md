# 25-day average stretch

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IDIwJSB1bmRlciB0aGUgMjUtZGF5IGF2ZXJhZ2UsIHNlbGwgYmFjayBhdCB0aGUgYXZlcmFnZS4Kc3RyYXRlZ3koIjI1LWRheSBhdmVyYWdlIHN0cmV0Y2giLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCm0gPSB0YS5zbWEoY2xvc2UsIDI1KQpkZXYgPSAoY2xvc2UgLSBtKSAvIG0gKiAxMDAKcGxvdChtKQppZiBkZXYgPD0gLTIwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNsb3NlID49IG0KICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=TQQQ&tf=1D&ref=gh-strat-ma25-stretch)**: no account needed.

## Rules (our version)

- Buy 20% or more under the 25-day average.
- Sell back at the average.
- Long only.
- Orders fill at the next bar.

## Tested on TQQQ, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | +34.5% |
| Buy and hold | +1,806.2% |
| Closed trades | 22 |
| Win rate | 31.82% |
| Profit factor | 1.303 |
| Max drawdown | 55.30% |

Read Dec 23, 19:18 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.
Only 22 trades: too few to judge.

Source: [ma25-stretch.pine](ma25-stretch.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
