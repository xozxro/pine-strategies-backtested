# 5 EMA alert candle short

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIFNob3J0IG9ubHkuIEFuIGFsZXJ0IGNhbmRsZSBzaXRzIGFib3ZlIHRoZSA1IEVNQTsgc2hvcnQgdGhlIGNsb3NlIHVuZGVyIGl0cyBsb3csIHN0b3AgYXQgaXRzIGhpZ2gsIDNSIHRhcmdldC4Kc3RyYXRlZ3koIjUgRU1BIGFsZXJ0IGNhbmRsZSBzaG9ydCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKZSA9IHRhLmVtYShjbG9zZSwgNSkKcGxvdChlKQp2YXIgZmxvYXQgYUxvID0gbmEKdmFyIGZsb2F0IGFIaSA9IG5hCmlmIGxvdyA-IGUKICAgIGFMbyA6PSBsb3cKICAgIGFIaSA6PSBoaWdoCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgbm90IG5hKGFMbykgYW5kIGNsb3NlIDwgYUxvIGFuZCBjbG9zZVsxXSA-PSBhTG8KICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQogICAgc3RyYXRlZ3kuZXhpdCgiWFMiLCAiU2hvcnQiLCBzdG9wID0gYUhpLCBsaW1pdCA9IGNsb3NlIC0gMyAqIChhSGkgLSBjbG9zZSkpCg&symbol=SPY&tf=1D&ref=gh-strat-ema-5)**: no account needed.

## Rules (our version)

- Wait for a candle entirely above the 5 EMA.
- Short when a close breaks under its low.
- Stop at its high.
- Target is 3 times the risk.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | −55.5% |
| Buy and hold | +224.0% |
| Closed trades | 241 |
| Win rate | 14.52% |
| Profit factor | 0.580 |
| Max drawdown | 57.65% |

Read Dec 23, 19:17 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [ema-5.pine](ema-5.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
