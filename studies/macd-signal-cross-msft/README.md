# MACD signal-line cross on MSFT: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJNQUNEIGNyb3NzLCBNU0ZUIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxKQpbbWFjZExpbmUsIHNpZ25hbCwgaGlzdF0gPSB0YS5tYWNkKGNsb3NlLCAxMiwgMjYsIDkpCmlmIHRhLmNyb3Nzb3ZlcihtYWNkTGluZSwgc2lnbmFsKQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgdGEuY3Jvc3N1bmRlcihtYWNkTGluZSwgc2lnbmFsKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=MSFT&tf=1D&ref=gh-study-macd-signal-cross-msft)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/macd-signal-cross-msft?ref=gh-study-macd-signal-cross-msft)**: trades, years and limits.

MACD signal-line cross on MSFT, tested Jan 2007 to Dec 2026 on 5,021 daily bars: 187 trades, 42% won, profit factor 1.03, net +14% against +1,312% for buy and hold.

## Rules

- MACD: 12-day EMA minus 26-day EMA of the close, with a 9-day EMA signal line.
- Entry: the MACD line crosses above the signal line. Buy at the next day's open.
- Exit: the MACD line crosses below the signal line. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: MSFT, 1D bars

| Measure | Result |
|---|---|
| Net profit | $13,696 (+13.7%) |
| Final equity | $89,776 |
| Buy and hold return | +1,311.9% |
| Yearly growth, strategy | +0.6% |
| Yearly growth, buy and hold | +14.2% |
| Trades | 187 |
| Win rate | 42.2% (79 of 187) |
| Profit factor | 1.03 |
| Max drawdown, strategy | $76,832 (46.8%) |
| Max drawdown, buy and hold | 59.1% |
| Average trade | $73 (+0.27%) |
| Average win | $5,476 |
| Average loss | $3,879 |
| Largest win | $21,367 |
| Largest loss | $14,681 |
| Time in the market | 54% |
| Commission paid | $7,969 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for MSFT, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [macd-signal-cross-msft.pine](macd-signal-cross-msft.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
