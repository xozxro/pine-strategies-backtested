# 50/200 moving average cross on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCI1MC8yMDAgY3Jvc3MsIFFRUSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKZmFzdCA9IHRhLnNtYShjbG9zZSwgNTApCnNsb3cgPSB0YS5zbWEoY2xvc2UsIDIwMCkKaWYgdGEuY3Jvc3NvdmVyKGZhc3QsIHNsb3cpCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCB0YS5jcm9zc3VuZGVyKGZhc3QsIHNsb3cpCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-study-golden-cross-50-200-qqq)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/golden-cross-50-200-qqq?ref=gh-study-golden-cross-50-200-qqq)**: trades, years and limits.

50/200 moving average cross on QQQ, tested Mar 2011 to Dec 2026 on 3,958 daily bars: 8 trades, 75% won, profit factor 36.76, net +533% against +1,058% for buy and hold.

## Rules

- Entry: the 50-day simple moving average of the close crosses above the 200-day. Buy at the next day's open.
- Exit: the 50-day crosses back below the 200-day. Sell at the next day's open.
- Long only. One position, the whole account.

## Results: QQQ, 1D bars

| Measure | Result |
|---|---|
| Net profit | $533,027 (+533.0%) |
| Final equity | $633,027 |
| Buy and hold return | +1,057.7% |
| Yearly growth, strategy | +12.4% |
| Yearly growth, buy and hold | +16.8% |
| Trades | 8 |
| Win rate | 75.0% (6 of 8) |
| Profit factor | 36.76 |
| Max drawdown, strategy | $19,800 (12.8%) |
| Max drawdown, buy and hold | 35.6% |
| Average trade | $66,628 (+29.64%) |
| Average win | $91,322 |
| Average loss | $7,454 |
| Largest win | $189,817 |
| Largest loss | $13,616 |
| Time in the market | 75% |
| Commission paid | $816 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open.
- Bars: daily bars for QQQ, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [golden-cross-50-200-qqq.pine](golden-cross-50-200-qqq.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
