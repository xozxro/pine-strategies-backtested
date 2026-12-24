# NR7 narrow-range breakout on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJOUjcgYnJlYWtvdXQsIFFRUSIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKcm5nID0gaGlnaCAtIGxvdwpucjcgPSBybmcgPD0gdGEubG93ZXN0KHJuZywgNykKdmFyIGZsb2F0IHNsID0gbmEKdmFyIGludCBoZWxkID0gMAppZiBucjcgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc2wgOj0gbG93CiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcsIHN0b3AgPSBoaWdoICsgc3ltaW5mby5taW50aWNrKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMAogICAgaGVsZCArPSAxCiAgICBzdHJhdGVneS5leGl0KCJTdG9wIiwgIkxvbmciLCBzdG9wID0gc2wpCmVsc2UKICAgIGhlbGQgOj0gMAppZiBoZWxkID49IDMKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-study-nr7-breakout-qqq)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/nr7-breakout-qqq?ref=gh-study-nr7-breakout-qqq)**: trades, years and limits.

NR7 narrow-range breakout on QQQ, tested Mar 2011 to Dec 2026 on 3,958 daily bars: 378 trades, 45% won, profit factor 1.07, net +19% against +1,058% for buy and hold.

## Rules

- Setup: a day whose high-low range is the smallest of the last 7 days (NR7).
- Entry: the next day, a stop order to buy one tick above the NR7 day's high.
- Stop: the low of the NR7 day. Time exit: sell at the close of the third day in the trade.
- Long only. One position, the whole account.

## Results: QQQ, 1D bars

| Measure | Result |
|---|---|
| Net profit | $19,453 (+19.5%) |
| Final equity | $119,453 |
| Buy and hold return | +1,057.7% |
| Yearly growth, strategy | +1.1% |
| Yearly growth, buy and hold | +16.8% |
| Trades | 378 |
| Win rate | 45.2% (171 of 378) |
| Profit factor | 1.07 |
| Max drawdown, strategy | $27,112 (19.7%) |
| Max drawdown, buy and hold | 35.6% |
| Average trade | $51 (+0.06%) |
| Average win | $1,632 |
| Average loss | $1,255 |
| Largest win | $6,709 |
| Largest loss | $5,823 |
| Time in the market | 20% |
| Commission paid | $15,830 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a day's close fills at the next day's open. A stop order fills at its price, or at the open if the day gaps through it.
- Bars: daily bars for QQQ, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [nr7-breakout-qqq.pine](nr7-breakout-qqq.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
