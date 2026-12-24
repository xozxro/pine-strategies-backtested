# Stochastic 20/80 cross on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTdG9jaGFzdGljIDIwLzgwIGNyb3NzIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gMTAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjA1LCBzbGlwcGFnZSA9IDIpCi8vIExvbmcgb25seS4gQnV5IHdoZW4gJUsgY3Jvc3NlcyB1cCB0aHJvdWdoICVEIHdoaWxlIGJvdGggYXJlIHVuZGVyIDIwLiBTZWxsIHdoZW4gJUsgY3Jvc3NlcyBkb3duIHRocm91Z2ggJUQgYWJvdmUgODAuCmsgPSB0YS5zbWEodGEuc3RvY2goY2xvc2UsIGhpZ2gsIGxvdywgMTQpLCAzKQpkID0gdGEuc21hKGssIDMpCmlmIHRhLmNyb3Nzb3ZlcihrLCBkKSBhbmQgayA8IDIwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIoaywgZCkgYW5kIGsgPiA4MAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-stochastic-20-80)**: no account needed.

## Rules

Long only. Buy when %K crosses up through %D while both are under 20. Sell when %K crosses down through %D above 80.

Orders fill at the next bar's open. One position, the whole account.

## Results: SPY, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +49.2% |
| Buy and hold | +227.3% |
| Trades | 25 |
| Win rate | 72.00% |
| Profit factor | 2.588 |
| Max drawdown | 26.13% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.
The tester flags this result: only 25 closed trades, too few to trust.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily SPY bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [stochastic-20-80.pine](stochastic-20-80.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
