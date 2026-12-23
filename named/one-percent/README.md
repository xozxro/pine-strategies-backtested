# 1 percent candle rule

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgMS0zJSBncmVlbiBjYW5kbGUsIHRyYWlsIHVuZGVyIHRoZSBwcmlvciBsb3cuCnN0cmF0ZWd5KCIxIHBlcmNlbnQgY2FuZGxlIHJ1bGUiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmJvZHkgPSAoY2xvc2UgLSBvcGVuKSAvIG9wZW4gKiAxMDAKdmFyIGZsb2F0IHRyYWlsID0gbmEKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBib2R5ID49IDEgYW5kIGJvZHkgPD0gMwogICAgdHJhaWwgOj0gbG93CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICB0cmFpbCA6PSBtYXRoLm1heCh0cmFpbCwgbG93WzFdKQogICAgaWYgY2xvc2UgPCB0cmFpbAogICAgICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=BTC&tf=1D&ref=gh-strat-one-percent)**: no account needed.

## Rules (our version)

- Buy after a green candle of 1% to 3%.
- Trail the stop under the prior bar's low.
- Sell on a close under the trail.
- Long only.
- Orders fill at the next bar.

## Tested on BTC, daily bars

Jul 2, 2021 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | +56.4% |
| Buy and hold | +40.2% |
| Closed trades | 256 |
| Win rate | 26.95% |
| Profit factor | 1.091 |
| Max drawdown | 56.65% |

Read Dec 23, 19:20 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [one-percent.pine](one-percent.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
