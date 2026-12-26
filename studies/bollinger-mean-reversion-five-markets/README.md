# Bollinger band mean reversion on five markets

Buy a close below the 20/2 lower band. Sell a close above the middle.  
It made money on all five markets. None lost.  
It lost to buy and hold on all five. SPY made +59.9% against +207.8%.  
BTC made +23.7% with a 55.9% max drawdown.

Hypothetical backtest results.

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgcmV2ZXJzaW9uLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCm1pZCA9IHRhLnNtYShjbG9zZSwgMjApCmRldiA9IDIgKiB0YS5zdGRldihjbG9zZSwgMjApCmxvd2VyID0gbWlkIC0gZGV2CmlmIGNsb3NlIDwgbG93ZXIgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgY2xvc2UgPiBtaWQKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-bollinger-mean-reversion-five-markets)**: no account needed.  
**[See all the backtests](https://sidechair.trading/backtests/matrix?ref=gh-study-bollinger-mean-reversion-five-markets)**

## Rules

- Bands: 20-day average of the close, 2 standard deviations either side.
- Buy at the next open after a close below the lower band.
- Sell at the next open after a close above the middle line.
- Long only, one position.

## Results: five markets, daily bars

| Market | Window | Bars | Return | Buy and hold | Trades | Win rate | Profit factor | Max drawdown | Run it | Full report |
|---|---|---|---|---|---|---|---|---|---|---|
| SPY | Dec 20, 2016 to Dec 16, 2026 | 2,511 | +59.9% | +207.8% | 46 | 82.6% | 2.92 | 29.1% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgcmV2ZXJzaW9uLCBTUFkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCm1pZCA9IHRhLnNtYShjbG9zZSwgMjApCmRldiA9IDIgKiB0YS5zdGRldihjbG9zZSwgMjApCmxvd2VyID0gbWlkIC0gZGV2CmlmIGNsb3NlIDwgbG93ZXIgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgY2xvc2UgPiBtaWQKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=SPY&tf=1D&ref=gh-study-bollinger-mean-reversion-five-markets) | [Report](https://sidechair.trading/backtests/matrix/bollinger-mean-reversion-spy?ref=gh-study-bollinger-mean-reversion-five-markets) |
| QQQ | Dec 20, 2016 to Dec 16, 2026 | 2,511 | +32.3% | +430.5% | 37 | 75.7% | 1.60 | 22.8% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgcmV2ZXJzaW9uLCBRUVEiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCm1pZCA9IHRhLnNtYShjbG9zZSwgMjApCmRldiA9IDIgKiB0YS5zdGRldihjbG9zZSwgMjApCmxvd2VyID0gbWlkIC0gZGV2CmlmIGNsb3NlIDwgbG93ZXIgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgY2xvc2UgPiBtaWQKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-study-bollinger-mean-reversion-five-markets) | [Report](https://sidechair.trading/backtests/matrix/bollinger-mean-reversion-qqq?ref=gh-study-bollinger-mean-reversion-five-markets) |
| ES | Dec 20, 2016 to Dec 16, 2026 | 2,514 | +38.5% | +211.5% | 46 | 69.6% | 2.16 | 29.8% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgcmV2ZXJzaW9uLCBFUyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKbWlkID0gdGEuc21hKGNsb3NlLCAyMCkKZGV2ID0gMiAqIHRhLnN0ZGV2KGNsb3NlLCAyMCkKbG93ZXIgPSBtaWQgLSBkZXYKaWYgY2xvc2UgPCBsb3dlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA-IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=ES&tf=1D&ref=gh-study-bollinger-mean-reversion-five-markets) | [Report](https://sidechair.trading/backtests/matrix/bollinger-mean-reversion-es?ref=gh-study-bollinger-mean-reversion-five-markets) |
| GC | Dec 20, 2016 to Dec 16, 2026 | 2,512 | +29.9% | +222.6% | 38 | 73.7% | 2.02 | 15.9% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgcmV2ZXJzaW9uLCBHQyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSA5NSwgcHlyYW1pZGluZyA9IDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDIsIHNsaXBwYWdlID0gMSkKbWlkID0gdGEuc21hKGNsb3NlLCAyMCkKZGV2ID0gMiAqIHRhLnN0ZGV2KGNsb3NlLCAyMCkKbG93ZXIgPSBtaWQgLSBkZXYKaWYgY2xvc2UgPCBsb3dlciBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPiAwIGFuZCBjbG9zZSA-IG1pZAogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=GC&tf=1D&ref=gh-study-bollinger-mean-reversion-five-markets) | [Report](https://sidechair.trading/backtests/matrix/bollinger-mean-reversion-gc?ref=gh-study-bollinger-mean-reversion-five-markets) |
| BTC | Jun 27, 2021 to Dec 17, 2026 | 2,000 | +23.7% | +38.7% | 33 | 69.7% | 1.21 | 55.9% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJCb2xsaW5nZXIgcmV2ZXJzaW9uLCBCVEMiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kucGVyY2VudF9vZl9lcXVpdHksIGRlZmF1bHRfcXR5X3ZhbHVlID0gOTUsIHB5cmFtaWRpbmcgPSAwLCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEpCm1pZCA9IHRhLnNtYShjbG9zZSwgMjApCmRldiA9IDIgKiB0YS5zdGRldihjbG9zZSwgMjApCmxvd2VyID0gbWlkIC0gZGV2CmlmIGNsb3NlIDwgbG93ZXIgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgY2xvc2UgPiBtaWQKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=BTC&tf=1D&ref=gh-study-bollinger-mean-reversion-five-markets) | [Report](https://sidechair.trading/backtests/matrix/bollinger-mean-reversion-btc?ref=gh-study-bollinger-mean-reversion-five-markets) |

ES is E-mini S&P 500 futures. GC is COMEX gold futures.

## Same family in this repo

[Bollinger reversion on IWM](../bollinger-band-reversion-iwm) runs the same rules from Jan 2007.  
It made +89.0% over 101 trades, against +228.6% for holding.

## Costs and assumptions

- Account: $100,000, 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick against you on every fill.
- ES and GC use continuous prices, with no contract multiplier, margin or roll cost.
- Max drawdown runs from the closed-trade peak. Open profit given back isn't counted.
- Taxes are left out.

Source: [bollinger-mean-reversion-five-markets.pine](bollinger-mean-reversion-five-markets.pine) is the SPY script. QQQ, ES, GC and BTC run it under their own title.
[All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
