# Outside bar continuation

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIEZvbGxvdyBhbiBvdXRzaWRlIGJhciB0aGF0IGNsb3NlcyBiZXlvbmQgdGhlIHByaW9yIHJhbmdlLiBTdG9wIGF0IGl0cyBvdGhlciBlbmQsIDJSIHRhcmdldC4Kc3RyYXRlZ3koIk91dHNpZGUgYmFyIGNvbnRpbnVhdGlvbiIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSBoaWdoID4gaGlnaFsxXSBhbmQgbG93IDwgbG93WzFdIGFuZCBjbG9zZSA-IGhpZ2hbMV0KZG4gPSBoaWdoID4gaGlnaFsxXSBhbmQgbG93IDwgbG93WzFdIGFuZCBjbG9zZSA8IGxvd1sxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIHVwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCiAgICBzdHJhdGVneS5leGl0KCJYTCIsICJMb25nIiwgc3RvcCA9IGxvdywgbGltaXQgPSBjbG9zZSArIDIgKiAoY2xvc2UgLSBsb3cpKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRuCiAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKICAgIHN0cmF0ZWd5LmV4aXQoIlhTIiwgIlNob3J0Iiwgc3RvcCA9IGhpZ2gsIGxpbWl0ID0gY2xvc2UgLSAyICogKGhpZ2ggLSBjbG9zZSkpCg&symbol=SPY&tf=1D&ref=gh-strat-outside-bar)**: no account needed.

## Rules (our version)

- Find a candle that engulfs the one before.
- Follow it if it closes beyond that range.
- Stop at its other end, target 2 times the risk.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −16.1% |
| Buy and hold | +224.1% |
| Closed trades | 143 |
| Win rate | 20.98% |
| Profit factor | 0.855 |
| Max drawdown | 37.03% |

Read Dec 23, 19:20 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [outside-bar.pine](outside-bar.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
