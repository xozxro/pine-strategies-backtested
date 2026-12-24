# Sell in May (Halloween) rule on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTZWxsIGluIE1heSwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQppbldpbnRlciA9IG1vbnRoID49IDExIG9yIG1vbnRoIDw9IDQKaWYgaW5XaW50ZXIgYW5kIG5vdCBpbldpbnRlclsxXQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBub3QgaW5XaW50ZXIgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-study-sell-in-may-halloween-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/sell-in-may-halloween-spy?ref=gh-study-sell-in-may-halloween-spy)**: trades, years and limits.

Sell in May (Halloween) rule on SPY, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 20 trades, 70% won, profit factor 3.72, net +157% against +389% for buy and hold.

## Rules

- Entry: the close of the first trading day of November triggers a buy at the next day's open.
- Exit: the close of the first trading day of May triggers a sell at the next day's open.
- Long only. Cash from May to October. One position, the whole account.

## Results: SPY, 1D bars

| Measure | Result |
|---|---|
| Net profit | $156,999 (+157.0%) |
| Final equity | $238,615 |
| Buy and hold return | +389.4% |
| Yearly growth, strategy | +4.8% |
| Yearly growth, buy and hold | +8.3% |
| Trades | 20 |
| Win rate | 70.0% (14 of 20) |
| Profit factor | 3.72 |
| Max drawdown, strategy | $52,542 (48.1%) |
| Max drawdown, buy and hold | 56.5% |
| Average trade | $7,850 (+5.48%) |
| Average win | $15,330 |
| Average loss | $9,604 |
| Largest win | $40,941 |
| Largest loss | $20,069 |
| Time in the market | 49% |
| Commission paid | $1,282 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for SPY, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [sell-in-may-halloween-spy.pine](sell-in-may-halloween-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
