# Double 7s mean reversion on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJEb3VibGUgN3MsIFNQWSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKdHJlbmQgPSB0YS5zbWEoY2xvc2UsIDIwMCkKaWYgY2xvc2UgPiB0cmVuZCBhbmQgY2xvc2UgPD0gdGEubG93ZXN0KGNsb3NlLCA3KSBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA-PSB0YS5oaWdoZXN0KGNsb3NlLCA3KQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-study-double-seven-mean-reversion-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/double-seven-mean-reversion-spy?ref=gh-study-double-seven-mean-reversion-spy)**: trades, years and limits.

Double 7s mean reversion on SPY, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 283 trades, 67% won, profit factor 1.81, net +148% against +389% for buy and hold.

## Rules

- Trend filter: the close is above its 200-day simple moving average.
- Entry: the close is the lowest close of the last 7 days. Buy at the next day's open.
- Exit: the close is the highest close of the last 7 days. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Net profit | $148,399 (+148.4%) |
| Final equity | $248,399 |
| Buy and hold return | +389.4% |
| Yearly growth, strategy | +4.7% |
| Yearly growth, buy and hold | +8.3% |
| Trades | 283 |
| Win rate | 66.8% (189 of 283) |
| Profit factor | 1.81 |
| Max drawdown, strategy | $30,250 (17.2%) |
| Max drawdown, buy and hold | 56.5% |
| Average trade | $524 (+0.35%) |
| Average win | $1,755 |
| Average loss | $1,949 |
| Largest win | $11,555 |
| Largest loss | $10,197 |
| Time in the market | 24% |
| Commission paid | $17,199 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for SPY, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [double-seven-mean-reversion-spy.pine](double-seven-mean-reversion-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
