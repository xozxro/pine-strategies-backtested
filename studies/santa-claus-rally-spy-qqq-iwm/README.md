# Santa Claus rally on SPY, QQQ and IWM

Buy before the last five trading days of December. Sell after the second of January.  
On SPY it won six seasons in a row, then lost the last three finished ones.  
All three markets trailed buy and hold by a wide margin; it's only in the market about seven days a year.  
Hypothetical backtest results.

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTYW50YSBDbGF1cyByYWxseSwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKLy8gRGVjZW1iZXIgc2Vzc2lvbnMgc3RpbGwgdG8gY29tZSBhZnRlciB0b2RheSwgbGVhdmluZyBvdXQgdGhlIENocmlzdG1hcyBtYXJrZXQgaG9saWRheQppbnQgbGVmdCA9IDAKaWYgbW9udGggPT0gMTIgYW5kIGRheW9mbW9udGggPCAzMQogICAgeG1hcyA9IGRheW9md2Vlayh0aW1lc3RhbXAoeWVhciwgMTIsIDI1LCAxMiwgMCkpCiAgICBob2xpZGF5ID0geG1hcyA9PSBkYXlvZndlZWsuc2F0dXJkYXkgPyAyNCA6IHhtYXMgPT0gZGF5b2Z3ZWVrLnN1bmRheSA_IDI2IDogMjUKICAgIGZvciBkID0gZGF5b2Ztb250aCArIDEgdG8gMzEKICAgICAgICBkb3cgPSBkYXlvZndlZWsodGltZXN0YW1wKHllYXIsIDEyLCBkLCAxMiwgMCkpCiAgICAgICAgaWYgZG93ICE9IGRheW9md2Vlay5zYXR1cmRheSBhbmQgZG93ICE9IGRheW9md2Vlay5zdW5kYXkgYW5kIGQgIT0gaG9saWRheQogICAgICAgICAgICBsZWZ0ICs9IDEKdmFyIGludCBqYW5TZXNzaW9uID0gMApqYW5TZXNzaW9uIDo9IG1vbnRoID09IDEgPyAobW9udGggIT0gbW9udGhbMV0gPyAxIDogamFuU2Vzc2lvbiArIDEpIDogMAovLyBCdXkgdGhlIGNsb3NlIGJlZm9yZSB0aGUgbGFzdCBmaXZlIHNlc3Npb25zIG9mIERlY2VtYmVyOyBzZWxsIHRoZSBjbG9zZSBvZiBKYW51YXJ5J3Mgc2Vjb25kIHNlc3Npb24KaWYgbW9udGggPT0gMTIgYW5kIGxlZnQgPT0gNQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgamFuU2Vzc2lvbiA9PSAyCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-strat-santa-claus-rally)**: no account needed.

## Published claim

Yale Hirsch named the pattern in the *Stock Trader's Almanac* in 1972. The [2019 Almanac figure, as cited on Wikipedia](https://en.wikipedia.org/wiki/Santa_Claus_rally), is a 1.3% average gain over the seven days since 1950.

Here, over nine finished seasons, the average after costs was +0.50% on SPY, +0.08% on QQQ and +0.25% on IWM.
That isn't a like-for-like test: nine seasons of ETFs against decades of the S&P 500.

## Rules

- Buy at the close of the session before December's last five trading days.
- Sell at the close of January's second trading day.
- Long only, one trade a season.

## Results: daily bars, Dec 28, 2016 to Dec 24, 2026

| Market | Return | Buy and hold | Closed trades | Win rate | Profit factor | Max drawdown | Run it |
|---|---|---|---|---|---|---|---|
| SPY | +5.1% | +226.7% | 9 | 66.67% | 3.965 | 3.09% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTYW50YSBDbGF1cyByYWxseSwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKLy8gRGVjZW1iZXIgc2Vzc2lvbnMgc3RpbGwgdG8gY29tZSBhZnRlciB0b2RheSwgbGVhdmluZyBvdXQgdGhlIENocmlzdG1hcyBtYXJrZXQgaG9saWRheQppbnQgbGVmdCA9IDAKaWYgbW9udGggPT0gMTIgYW5kIGRheW9mbW9udGggPCAzMQogICAgeG1hcyA9IGRheW9md2Vlayh0aW1lc3RhbXAoeWVhciwgMTIsIDI1LCAxMiwgMCkpCiAgICBob2xpZGF5ID0geG1hcyA9PSBkYXlvZndlZWsuc2F0dXJkYXkgPyAyNCA6IHhtYXMgPT0gZGF5b2Z3ZWVrLnN1bmRheSA_IDI2IDogMjUKICAgIGZvciBkID0gZGF5b2Ztb250aCArIDEgdG8gMzEKICAgICAgICBkb3cgPSBkYXlvZndlZWsodGltZXN0YW1wKHllYXIsIDEyLCBkLCAxMiwgMCkpCiAgICAgICAgaWYgZG93ICE9IGRheW9md2Vlay5zYXR1cmRheSBhbmQgZG93ICE9IGRheW9md2Vlay5zdW5kYXkgYW5kIGQgIT0gaG9saWRheQogICAgICAgICAgICBsZWZ0ICs9IDEKdmFyIGludCBqYW5TZXNzaW9uID0gMApqYW5TZXNzaW9uIDo9IG1vbnRoID09IDEgPyAobW9udGggIT0gbW9udGhbMV0gPyAxIDogamFuU2Vzc2lvbiArIDEpIDogMAovLyBCdXkgdGhlIGNsb3NlIGJlZm9yZSB0aGUgbGFzdCBmaXZlIHNlc3Npb25zIG9mIERlY2VtYmVyOyBzZWxsIHRoZSBjbG9zZSBvZiBKYW51YXJ5J3Mgc2Vjb25kIHNlc3Npb24KaWYgbW9udGggPT0gMTIgYW5kIGxlZnQgPT0gNQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgamFuU2Vzc2lvbiA9PSAyCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=SPY&tf=1D&ref=gh-strat-santa-claus-rally) |
| QQQ | +1.1% | +462.4% | 9 | 44.44% | 1.133 | 5.83% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTYW50YSBDbGF1cyByYWxseSwgUVFRIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKLy8gRGVjZW1iZXIgc2Vzc2lvbnMgc3RpbGwgdG8gY29tZSBhZnRlciB0b2RheSwgbGVhdmluZyBvdXQgdGhlIENocmlzdG1hcyBtYXJrZXQgaG9saWRheQppbnQgbGVmdCA9IDAKaWYgbW9udGggPT0gMTIgYW5kIGRheW9mbW9udGggPCAzMQogICAgeG1hcyA9IGRheW9md2Vlayh0aW1lc3RhbXAoeWVhciwgMTIsIDI1LCAxMiwgMCkpCiAgICBob2xpZGF5ID0geG1hcyA9PSBkYXlvZndlZWsuc2F0dXJkYXkgPyAyNCA6IHhtYXMgPT0gZGF5b2Z3ZWVrLnN1bmRheSA_IDI2IDogMjUKICAgIGZvciBkID0gZGF5b2Ztb250aCArIDEgdG8gMzEKICAgICAgICBkb3cgPSBkYXlvZndlZWsodGltZXN0YW1wKHllYXIsIDEyLCBkLCAxMiwgMCkpCiAgICAgICAgaWYgZG93ICE9IGRheW9md2Vlay5zYXR1cmRheSBhbmQgZG93ICE9IGRheW9md2Vlay5zdW5kYXkgYW5kIGQgIT0gaG9saWRheQogICAgICAgICAgICBsZWZ0ICs9IDEKdmFyIGludCBqYW5TZXNzaW9uID0gMApqYW5TZXNzaW9uIDo9IG1vbnRoID09IDEgPyAobW9udGggIT0gbW9udGhbMV0gPyAxIDogamFuU2Vzc2lvbiArIDEpIDogMAovLyBCdXkgdGhlIGNsb3NlIGJlZm9yZSB0aGUgbGFzdCBmaXZlIHNlc3Npb25zIG9mIERlY2VtYmVyOyBzZWxsIHRoZSBjbG9zZSBvZiBKYW51YXJ5J3Mgc2Vjb25kIHNlc3Npb24KaWYgbW9udGggPT0gMTIgYW5kIGxlZnQgPT0gNQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgamFuU2Vzc2lvbiA9PSAyCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=QQQ&tf=1D&ref=gh-strat-santa-claus-rally) |
| IWM | +2.5% | +95.8% | 9 | 66.67% | 1.433 | 4.62% | [Run it](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJTYW50YSBDbGF1cyByYWxseSwgSVdNIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLnBlcmNlbnQsIGNvbW1pc3Npb25fdmFsdWUgPSAwLjAyLCBzbGlwcGFnZSA9IDEsIHByb2Nlc3Nfb3JkZXJzX29uX2Nsb3NlID0gdHJ1ZSkKLy8gRGVjZW1iZXIgc2Vzc2lvbnMgc3RpbGwgdG8gY29tZSBhZnRlciB0b2RheSwgbGVhdmluZyBvdXQgdGhlIENocmlzdG1hcyBtYXJrZXQgaG9saWRheQppbnQgbGVmdCA9IDAKaWYgbW9udGggPT0gMTIgYW5kIGRheW9mbW9udGggPCAzMQogICAgeG1hcyA9IGRheW9md2Vlayh0aW1lc3RhbXAoeWVhciwgMTIsIDI1LCAxMiwgMCkpCiAgICBob2xpZGF5ID0geG1hcyA9PSBkYXlvZndlZWsuc2F0dXJkYXkgPyAyNCA6IHhtYXMgPT0gZGF5b2Z3ZWVrLnN1bmRheSA_IDI2IDogMjUKICAgIGZvciBkID0gZGF5b2Ztb250aCArIDEgdG8gMzEKICAgICAgICBkb3cgPSBkYXlvZndlZWsodGltZXN0YW1wKHllYXIsIDEyLCBkLCAxMiwgMCkpCiAgICAgICAgaWYgZG93ICE9IGRheW9md2Vlay5zYXR1cmRheSBhbmQgZG93ICE9IGRheW9md2Vlay5zdW5kYXkgYW5kIGQgIT0gaG9saWRheQogICAgICAgICAgICBsZWZ0ICs9IDEKdmFyIGludCBqYW5TZXNzaW9uID0gMApqYW5TZXNzaW9uIDo9IG1vbnRoID09IDEgPyAobW9udGggIT0gbW9udGhbMV0gPyAxIDogamFuU2Vzc2lvbiArIDEpIDogMAovLyBCdXkgdGhlIGNsb3NlIGJlZm9yZSB0aGUgbGFzdCBmaXZlIHNlc3Npb25zIG9mIERlY2VtYmVyOyBzZWxsIHRoZSBjbG9zZSBvZiBKYW51YXJ5J3Mgc2Vjb25kIHNlc3Npb24KaWYgbW9udGggPT0gMTIgYW5kIGxlZnQgPT0gNQogICAgc3RyYXRlZ3kuZW50cnkoIkxvbmciLCBzdHJhdGVneS5sb25nKQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgamFuU2Vzc2lvbiA9PSAyCiAgICBzdHJhdGVneS5jbG9zZSgiTG9uZyIpCg&symbol=IWM&tf=1D&ref=gh-strat-santa-claus-rally) |

Return includes the 2026 season, still open and marked at the Dec 24 close. The other columns count closed trades only.
The 2016 season is missing because the data starts after its entry date.

## Every season

| Season | SPY | QQQ | IWM |
|---|---|---|---|
| 2017 to 2018 | +1.03% | +1.52% | +0.33% |
| 2018 to 2019 | +1.41% | +1.47% | +2.97% |
| 2019 to 2020 | +0.32% | +1.07% | −0.76% |
| 2020 to 2021 | +0.98% | +1.14% | −1.38% |
| 2021 to 2022 | +1.43% | −0.16% | +1.27% |
| 2022 to 2023 | +0.75% | −0.43% | +1.08% |
| 2023 to 2024 | −0.87% | −2.36% | −2.76% |
| 2024 to 2025 | −0.50% | −0.86% | +1.31% |
| 2025 to 2026 | −0.08% | −0.71% | +0.21% |
| 2026, open | +0.75% | +0.49% | +0.42% |
| Seasons won (closed) | 6 of 9 | 4 of 9 | 6 of 9 |

## Costs and assumptions

- Account: $100,000, 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick against you on every fill.
- Orders fill at the close of the signal bar.
- Max drawdown runs from the closed-trade peak. Open profit given back isn't counted.
- Cash earns nothing between seasons. Taxes are left out.
- Nine closed trades is too few to prove anything.

Source: [santa-claus-rally-spy-qqq-iwm.pine](santa-claus-rally-spy-qqq-iwm.pine) is the SPY script; the QQQ and IWM links differ only in the title. Read Dec 26, 2026.

[All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
