# Bollinger squeeze breakout on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgc3F1ZWV6ZSBicmVha291dCwgUVFRIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQpbbWlkLCB1cHBlciwgbG93ZXJdID0gdGEuYmIoY2xvc2UsIDIwLCAyKQp3aWR0aCA9ICh1cHBlciAtIGxvd2VyKSAvIG1pZApzcXVlZXplID0gd2lkdGggPD0gdGEubG93ZXN0KHdpZHRoLCAxMjApCnJlY2VudCA9IHRhLmJhcnNzaW5jZShzcXVlZXplKSA8PSA1CmlmIHJlY2VudCBhbmQgY2xvc2UgPiB1cHBlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA8IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-study-bollinger-squeeze-breakout-qqq)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/bollinger-squeeze-breakout-qqq?ref=gh-study-bollinger-squeeze-breakout-qqq)**: trades, years and limits.

Bollinger squeeze breakout on QQQ, tested Mar 2011 to Dec 2026 on 3,958 daily bars: 17 trades, 29% won, profit factor 0.88, net -2% against +1,058% for buy and hold.

## Rules

- Squeeze: the 20-day Bollinger Band width (2 standard deviations) is the lowest of the last 120 days.
- Entry: within 5 days of a squeeze, the close is above the upper band. Buy at the next day's open.
- Exit: the close falls below the 20-day moving average. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: QQQ, 1D bars

| Measure | Result |
|---|---|
| Net profit | -$2,474 (-2.5%) |
| Final equity | $97,526 |
| Buy and hold return | +1,057.7% |
| Yearly growth, strategy | -0.2% |
| Yearly growth, buy and hold | +16.8% |
| Trades | 17 |
| Win rate | 29.4% (5 of 17) |
| Profit factor | 0.88 |
| Max drawdown, strategy | $10,303 (10.2%) |
| Max drawdown, buy and hold | 35.6% |
| Average trade | -$146 (-0.12%) |
| Average win | $3,659 |
| Average loss | $1,731 |
| Largest win | $5,753 |
| Largest loss | $3,470 |
| Time in the market | 6% |
| Commission paid | $641 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for QQQ, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [bollinger-squeeze-breakout-qqq.pine](bollinger-squeeze-breakout-qqq.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
