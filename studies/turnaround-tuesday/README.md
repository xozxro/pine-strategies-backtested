# Turnaround Tuesday: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQSBkb3duIE1vbmRheSBidXlzIHRoZSBuZXh0IG9wZW47IGEgY2xvc2UgYWJvdmUgdGhlIHByaW9yIGhpZ2ggc2VsbHMuCnN0cmF0ZWd5KCJUdXJuYXJvdW5kIFR1ZXNkYXkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmRvd25Nb25kYXkgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLm1vbmRheSBhbmQgY2xvc2UgPCBjbG9zZVsxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRvd25Nb25kYXkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID4gaGlnaFsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-turnaround-tuesday)**

## Rules

- Buy after a Monday that closes below the prior close.
- Sell after a close above the prior bar's high.
- Long only.

Orders fill at the next bar's open. One position, the whole account.

## Results: five markets, 1D bars

Stocks and GLD: Dec 28, 2016 to Dec 24, 2026.
BTC: Jul 5, 2021 to Dec 26, 2026.

| Market | Return | Buy and hold | Trades | Win rate | Profit factor | Tester drawdown | Worst fall, daily closes | Run it |
|---|---|---|---|---|---|---|---|---|
| SPY | +37.7% | +226.7% | 187 | 66.31% | 1.467 | 21.16% | 19.08% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQSBkb3duIE1vbmRheSBidXlzIHRoZSBuZXh0IG9wZW47IGEgY2xvc2UgYWJvdmUgdGhlIHByaW9yIGhpZ2ggc2VsbHMuCnN0cmF0ZWd5KCJUdXJuYXJvdW5kIFR1ZXNkYXkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmRvd25Nb25kYXkgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLm1vbmRheSBhbmQgY2xvc2UgPCBjbG9zZVsxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRvd25Nb25kYXkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID4gaGlnaFsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=SPY&tf=1D&ref=gh-strat-turnaround-tuesday) |
| QQQ | +122.1% | +462.4% | 196 | 59.18% | 1.916 | 12.47% | 12.66% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQSBkb3duIE1vbmRheSBidXlzIHRoZSBuZXh0IG9wZW47IGEgY2xvc2UgYWJvdmUgdGhlIHByaW9yIGhpZ2ggc2VsbHMuCnN0cmF0ZWd5KCJUdXJuYXJvdW5kIFR1ZXNkYXkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmRvd25Nb25kYXkgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLm1vbmRheSBhbmQgY2xvc2UgPCBjbG9zZVsxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRvd25Nb25kYXkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID4gaGlnaFsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=QQQ&tf=1D&ref=gh-strat-turnaround-tuesday) |
| IWM | +13.6% | +95.8% | 201 | 57.21% | 1.087 | 39.56% | 35.36% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQSBkb3duIE1vbmRheSBidXlzIHRoZSBuZXh0IG9wZW47IGEgY2xvc2UgYWJvdmUgdGhlIHByaW9yIGhpZ2ggc2VsbHMuCnN0cmF0ZWd5KCJUdXJuYXJvdW5kIFR1ZXNkYXkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmRvd25Nb25kYXkgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLm1vbmRheSBhbmQgY2xvc2UgPCBjbG9zZVsxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRvd25Nb25kYXkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID4gaGlnaFsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=IWM&tf=1D&ref=gh-strat-turnaround-tuesday) |
| GLD | −3.5% | +206.7% | 226 | 48.67% | 0.959 | 19.07% | 19.01% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQSBkb3duIE1vbmRheSBidXlzIHRoZSBuZXh0IG9wZW47IGEgY2xvc2UgYWJvdmUgdGhlIHByaW9yIGhpZ2ggc2VsbHMuCnN0cmF0ZWd5KCJUdXJuYXJvdW5kIFR1ZXNkYXkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmRvd25Nb25kYXkgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLm1vbmRheSBhbmQgY2xvc2UgPCBjbG9zZVsxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRvd25Nb25kYXkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID4gaGlnaFsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=GLD&tf=1D&ref=gh-strat-turnaround-tuesday) |
| BTC | +107.2% | +41.5% | 161 | 55.28% | 1.300 | 36.38% | 32.92% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02Ci8vIExvbmcgb25seS4gQSBkb3duIE1vbmRheSBidXlzIHRoZSBuZXh0IG9wZW47IGEgY2xvc2UgYWJvdmUgdGhlIHByaW9yIGhpZ2ggc2VsbHMuCnN0cmF0ZWd5KCJUdXJuYXJvdW5kIFR1ZXNkYXkiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAsIGRlZmF1bHRfcXR5X3R5cGUgPSBzdHJhdGVneS5wZXJjZW50X29mX2VxdWl0eSwgZGVmYXVsdF9xdHlfdmFsdWUgPSAxMDAsIGNvbW1pc3Npb25fdHlwZSA9IHN0cmF0ZWd5LmNvbW1pc3Npb24ucGVyY2VudCwgY29tbWlzc2lvbl92YWx1ZSA9IDAuMDUsIHNsaXBwYWdlID0gMikKCmRvd25Nb25kYXkgPSBkYXlvZndlZWsgPT0gZGF5b2Z3ZWVrLm1vbmRheSBhbmQgY2xvc2UgPCBjbG9zZVsxXQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGRvd25Nb25kYXkKICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAgYW5kIGNsb3NlID4gaGlnaFsxXQogICAgc3RyYXRlZ3kuY2xvc2UoIkxvbmciKQo&symbol=BTC&tf=1D&ref=gh-strat-turnaround-tuesday) |

Read Dec 26, 01:06 to 01:16 UTC.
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

Source: [turnaround-tuesday.pine](turnaround-tuesday.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
