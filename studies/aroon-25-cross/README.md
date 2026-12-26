# Aroon 25 cross: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSAxMDAgKiAodGEuaGlnaGVzdGJhcnMoaGlnaCwgMjYpICsgMjUpIC8gMjUKZG4gPSAxMDAgKiAodGEubG93ZXN0YmFycyhsb3csIDI2KSArIDI1KSAvIDI1CmlmIHRhLmNyb3Nzb3Zlcih1cCwgZG4pCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-aroon-25-cross)**

## Rules

- Aroon Up tracks how recent the 25-bar high is.
- Aroon Down does the same for the low.
- Buy when Up crosses above Down.
- Sell when Up crosses below Down.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Dec 28, 2016 to Dec 24, 2026.
BTC: Jul 5, 2021 to Dec 26, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Tester drawdown | Worst fall, daily closes | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +109.5% | +226.7% | 37 | 56.76% | 3.279 | 13.09% | 16.15% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSAxMDAgKiAodGEuaGlnaGVzdGJhcnMoaGlnaCwgMjYpICsgMjUpIC8gMjUKZG4gPSAxMDAgKiAodGEubG93ZXN0YmFycyhsb3csIDI2KSArIDI1KSAvIDI1CmlmIHRhLmNyb3Nzb3Zlcih1cCwgZG4pCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-aroon-25-cross) |
| QQQ | +194.4% | +462.4% | 41 | 48.78% | 2.598 | 18.02% | 21.86% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSAxMDAgKiAodGEuaGlnaGVzdGJhcnMoaGlnaCwgMjYpICsgMjUpIC8gMjUKZG4gPSAxMDAgKiAodGEubG93ZXN0YmFycyhsb3csIDI2KSArIDI1KSAvIDI1CmlmIHRhLmNyb3Nzb3Zlcih1cCwgZG4pCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-strat-aroon-25-cross) |
| IWM | +85.2% | +95.8% | 56 | 39.29% | 1.765 | 22.68% | 22.90% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSAxMDAgKiAodGEuaGlnaGVzdGJhcnMoaGlnaCwgMjYpICsgMjUpIC8gMjUKZG4gPSAxMDAgKiAodGEubG93ZXN0YmFycyhsb3csIDI2KSArIDI1KSAvIDI1CmlmIHRhLmNyb3Nzb3Zlcih1cCwgZG4pCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=IWM&tf=1D&ref=gh-strat-aroon-25-cross) |
| GLD | +87.3% | +206.7% | 56 | 44.64% | 2.039 | 15.40% | 19.42% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSAxMDAgKiAodGEuaGlnaGVzdGJhcnMoaGlnaCwgMjYpICsgMjUpIC8gMjUKZG4gPSAxMDAgKiAodGEubG93ZXN0YmFycyhsb3csIDI2KSArIDI1KSAvIDI1CmlmIHRhLmNyb3Nzb3Zlcih1cCwgZG4pCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=GLD&tf=1D&ref=gh-strat-aroon-25-cross) |
| BTC | +94.7% | +41.2% | 46 | 30.43% | 1.412 | 37.06% | 45.19% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQXJvb24oMjUpIFVwIGNyb3NzaW5nIERvd24uCnN0cmF0ZWd5KCJBcm9vbiAyNSBjcm9zcyIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQoKdXAgPSAxMDAgKiAodGEuaGlnaGVzdGJhcnMoaGlnaCwgMjYpICsgMjUpIC8gMjUKZG4gPSAxMDAgKiAodGEubG93ZXN0YmFycyhsb3csIDI2KSArIDI1KSAvIDI1CmlmIHRhLmNyb3Nzb3Zlcih1cCwgZG4pCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIHRhLmNyb3NzdW5kZXIodXAsIGRuKQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=BTC&tf=1D&ref=gh-strat-aroon-25-cross) |

Read Dec 26, 01:14 to 01:18 UTC.
BTC's last bar was still open. Stock and GLD bars had closed.
Tester drawdown runs from the closed-trade peak.
Worst fall marks open positions daily.
Return counts any open trade.
Trades, win rate and profit factor count closed trades only.
The tester counts margin-call trims as trades, which lowers the win rate.

Hypothetical results.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily, from Sidechair's own market data.
- Taxes are left out.

Source: [aroon-25-cross.pine](aroon-25-cross.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
