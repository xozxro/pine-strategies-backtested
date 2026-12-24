# Williams %R reversal on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJXaWxsaWFtcyAlUiByZXZlcnNhbCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQovLyBMb25nIG9ubHkuIEluIGFuIHVwdHJlbmQgKGNsb3NlIG92ZXIgdGhlIDIwMC1kYXkgYXZlcmFnZSksIGJ1eSB3aGVuIFdpbGxpYW1zICVSICgxNCkgZHJvcHMgYmVsb3cgLTkwLgovLyBTZWxsIHdoZW4gaXQgcmlzZXMgYWJvdmUgLTMwLgp3ciA9IHRhLndwcigxNCkKdHJlbmQgPSB0YS5zbWEoY2xvc2UsIDIwMCkKaWYgY2xvc2UgPiB0cmVuZCBhbmQgd3IgPCAtOTAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgd3IgPiAtMzAKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-williams-r)**: no account needed.

## Rules

Long only. In an uptrend (close over the 200-day average), buy when Williams %R (14) drops below -90. Sell when it rises above -30.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +17.4% |
| Buy and hold | +227.2% |
| Trades | 42 |
| Win rate | 71.43% |
| Profit factor | 1.454 |
| Max drawdown | 32.51% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [williams-r.pine](williams-r.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
