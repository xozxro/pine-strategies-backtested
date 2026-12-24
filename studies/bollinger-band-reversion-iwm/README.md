# Bollinger Band reversion on IWM: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgQmFuZCByZXZlcnNpb24sIElXTSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKW21pZCwgdXBwZXIsIGxvd2VyXSA9IHRhLmJiKGNsb3NlLCAyMCwgMikKaWYgY2xvc2UgPCBsb3dlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA-IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=IWM&tf=1D&ref=gh-study-bollinger-band-reversion-iwm)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/bollinger-band-reversion-iwm?ref=gh-study-bollinger-band-reversion-iwm)**: trades, years and limits.

Bollinger Band reversion on IWM, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 101 trades, 73% won, profit factor 1.48, net +89% against +229% for buy and hold.

## Rules

- Entry: the close is below the lower Bollinger Band (20 days, 2 standard deviations). Buy at the next day's open.
- Exit: the close is above the 20-day moving average (the middle band). Sell at the next day's open.
- Long only. One position, the whole account.

## Results: IWM, 1D bars

| Measure | Result |
|---|---|
| Net profit | $89,020 (+89.0%) |
| Final equity | $189,020 |
| Buy and hold return | +228.6% |
| Yearly growth, strategy | +3.2% |
| Yearly growth, buy and hold | +6.1% |
| Trades | 101 |
| Win rate | 73.3% (74 of 101) |
| Profit factor | 1.48 |
| Max drawdown, strategy | $75,916 (39.1%) |
| Max drawdown, buy and hold | 59.5% |
| Average trade | $881 (+0.79%) |
| Average win | $3,723 |
| Average loss | $6,907 |
| Largest win | $10,064 |
| Largest loss | $46,000 |
| Time in the market | 23% |
| Commission paid | $5,602 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for IWM, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [bollinger-band-reversion-iwm.pine](bollinger-band-reversion-iwm.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
