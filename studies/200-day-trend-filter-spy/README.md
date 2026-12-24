# 200-day trend filter on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCIyMDAtZGF5IHRyZW5kIGZpbHRlciwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQp0cmVuZCA9IHRhLnNtYShjbG9zZSwgMjAwKQppZiBjbG9zZSA-IHRyZW5kIGFuZCBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgY2xvc2UgPCB0cmVuZCBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-200-day-trend-filter-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/200-day-trend-filter-spy?ref=gh-study-200-day-trend-filter-spy)**: trades, years and limits.

200-day trend filter on SPY, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 60 trades, 32% won, profit factor 2.92, net +219% against +389% for buy and hold.

## Rules

- Entry: the close is above its 200-day simple moving average. Buy at the next day's open.
- Exit: the close is below its 200-day simple moving average. Sell at the next day's open.
- Long only. Cash while out. One position, the whole account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Net profit | $218,917 (+218.9%) |
| Final equity | $318,917 |
| Buy and hold return | +389.4% |
| Yearly growth, strategy | +6.0% |
| Yearly growth, buy and hold | +8.3% |
| Trades | 60 |
| Win rate | 31.7% (19 of 60) |
| Profit factor | 2.92 |
| Max drawdown, strategy | $30,999 (13.4%) |
| Max drawdown, buy and hold | 56.5% |
| Average trade | $3,649 (+2.42%) |
| Average win | $17,522 |
| Average loss | $2,781 |
| Largest win | $65,727 |
| Largest loss | $7,510 |
| Time in the market | 73% |
| Commission paid | $3,662 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for SPY, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [200-day-trend-filter-spy.pine](200-day-trend-filter-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
