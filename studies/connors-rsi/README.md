# Connors RSI pullback on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJDb25ub3JzIFJTSSBwdWxsYmFjayIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQovLyBMb25nIG9ubHkuIEluIGFuIHVwdHJlbmQgKGNsb3NlIG92ZXIgdGhlIDIwMC1kYXkgYXZlcmFnZSksIGJ1eSB3aGVuIENvbm5vcnMgUlNJIGRyb3BzIGJlbG93IDEwLgovLyBTZWxsIHdoZW4gdGhlIGNsb3NlIGlzIGJhY2sgYWJvdmUgaXRzIDUtZGF5IGF2ZXJhZ2UuCnN0cmVhayA9IDAuMApzdHJlYWsgOj0gY2xvc2UgPiBjbG9zZVsxXSA_IChzdHJlYWtbMV0gPiAwID8gc3RyZWFrWzFdICsgMSA6IDEpIDogY2xvc2UgPCBjbG9zZVsxXSA_IChzdHJlYWtbMV0gPCAwID8gc3RyZWFrWzFdIC0gMSA6IC0xKSA6IDAKY3JzaSA9ICh0YS5yc2koY2xvc2UsIDMpICsgdGEucnNpKHN0cmVhaywgMikgKyB0YS5wZXJjZW50cmFuayh0YS5yb2MoY2xvc2UsIDEpLCAxMDApKSAvIDMKdHJlbmQgPSB0YS5zbWEoY2xvc2UsIDIwMCkKZXhpdE1hID0gdGEuc21hKGNsb3NlLCA1KQppZiBjbG9zZSA-IHRyZW5kIGFuZCBjcnNpIDwgMTAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgY2xvc2UgPiBleGl0TWEKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-connors-rsi)**: no account needed.

## Rules

Long only. In an uptrend (close over the 200-day average), buy when Connors RSI drops below 10. Sell when the close is back above its 5-day average.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +14.0% |
| Buy and hold | +227.2% |
| Trades | 27 |
| Win rate | 70.37% |
| Profit factor | 2.274 |
| Max drawdown | 12.15% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.
The tester flags this result: only 27 closed trades, too few to trust.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [connors-rsi.pine](connors-rsi.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
