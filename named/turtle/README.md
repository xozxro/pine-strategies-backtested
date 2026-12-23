# Turtle 20/10 breakout

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQnV5IGEgY2xvc2UgYWJvdmUgdGhlIDIwLWRheSBoaWdoLgovLyBTZWxsIGEgY2xvc2UgYmVsb3cgdGhlIDEwLWRheSBsb3cgb3IgMiBBVFIgdW5kZXIgdGhlIHNpZ25hbCBjbG9zZS4Kc3RyYXRlZ3koIlR1cnRsZSAyMC8xMCBicmVha291dCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKaGkgPSB0YS5oaWdoZXN0KGhpZ2gsIDIwKVsxXQpsbyA9IHRhLmxvd2VzdChsb3csIDEwKVsxXQpuID0gdGEuYXRyKDIwKQp2YXIgZmxvYXQgc3RvcFB4ID0gbmEKcGxvdChoaSwgY29sb3IgPSBjb2xvci5ncmVlbikKcGxvdChsbywgY29sb3IgPSBjb2xvci5yZWQpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMCBhbmQgY2xvc2UgPiBoaQogICAgc3RvcFB4IDo9IGNsb3NlIC0gMiAqIG4KICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIChjbG9zZSA8IGxvIG9yIGNsb3NlIDwgc3RvcFB4KQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-turtle)**: no account needed.

## Rules (our version)

- Buy when the close beats the highest high of 20 days.
- Sell when the close drops under the 10-day low.
- Sell too if it closes 2 ATR under the signal.
- Long only.
- Orders fill at the next bar.

## Tested on SPY, daily bars

Dec 27, 2016 to Dec 23, 2026.

| Measure | Result |
|---|---|
| Return | +98.8% |
| Buy and hold | +224.1% |
| Closed trades | 48 |
| Win rate | 52.08% |
| Profit factor | 3.022 |
| Max drawdown | 6.34% |

Read Dec 23, 19:15 UTC, with that day's bar still open.
Return counts any open trade.
Costs: 0.05% commission, 2 ticks slippage, $10,000 account, 100% of equity per trade.

Source: [turtle.pine](turtle.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
