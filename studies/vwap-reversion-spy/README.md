# VWAP reversion on SPY: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJWV0FQIHJldmVyc2lvbiwgU1BZIiwgb3ZlcmxheSA9IHRydWUsIGluaXRpYWxfY2FwaXRhbCA9IDEwMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDk1LCBweXJhbWlkaW5nID0gMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wMiwgc2xpcHBhZ2UgPSAxLCBwcm9jZXNzX29yZGVyc19vbl9jbG9zZSA9IHRydWUpClt2dywgdXBwZXIsIGxvd2VyXSA9IHRhLnZ3YXAoaGxjMywgc2Vzc2lvbi5pc2ZpcnN0YmFyLCAxLjUpClt2dzMsIHVwcGVyMywgbG93ZXIzXSA9IHRhLnZ3YXAoaGxjMywgc2Vzc2lvbi5pc2ZpcnN0YmFyLCAzKQptaW5zSW4gPSAoaG91ciAtIDkpICogNjAgKyBtaW51dGUgLSAzMApsYXN0QmFyID0gaG91ciA9PSAxNSBhbmQgbWludXRlID49IDQ1CmNhblRyYWRlID0gbWluc0luID49IDMwIGFuZCBub3QgbGFzdEJhcgppZiBjYW5UcmFkZSBhbmQgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA9PSAwIGFuZCBjbG9zZSA8IGxvd2VyCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNhblRyYWRlIGFuZCBzdHJhdGVneS5wb3NpdGlvbl9zaXplID09IDAgYW5kIGNsb3NlID4gdXBwZXIKICAgIHN0cmF0ZWd5LmVudHJ5KCJTaG9ydCIsIHN0cmF0ZWd5LnNob3J0KQppZiBzdHJhdGVneS5wb3NpdGlvbl9zaXplID4gMCBhbmQgKGNsb3NlID49IHZ3IG9yIGNsb3NlIDw9IGxvd2VyMykKICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA8IDAgYW5kIChjbG9zZSA8PSB2dyBvciBjbG9zZSA-PSB1cHBlcjMpCiAgICBzdHJhdGVneS5jbG9zZSgiU2hvcnQiKQppZiBsYXN0QmFyCiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQo&symbol=SPY&tf=15m&ref=gh-study-vwap-reversion-spy)**: no account needed.
**[Read the full study](https://sidechair.trading/backtests/vwap-reversion-spy?ref=gh-study-vwap-reversion-spy)**: trades, years and limits.

VWAP reversion on SPY, tested Jan 2024 to Dec 2026 on 19,226 15-minute bars: 1420 trades, 57% won, profit factor 0.58, net -58% against +46% for buy and hold.

## Rules

- VWAP: the volume-weighted average price of the regular session so far, reset each day. Bands at 1.5 standard deviations.
- Long: after 10:00 New York time, a 15-minute close below the lower band. Short: a close above the upper band.
- Exit: the close crosses back to VWAP. Stop: a close 1 band-width beyond the entry band, taken as 3 standard deviations from VWAP.
- Flat at the close of the last 15-minute bar of the day (15:45 to 16:00). No overnight positions.

## Results: SPY, 15m bars

| Measure | Result |
|---|---|
| Net profit | -$58,363 (-58.4%) |
| Final equity | $41,637 |
| Buy and hold return | +45.8% |
| Yearly growth, strategy | -25.7% |
| Yearly growth, buy and hold | +13.6% |
| Trades | 1420 |
| Win rate | 56.5% (803 of 1420) |
| Profit factor | 0.58 |
| Max drawdown, strategy | $58,920 (58.6%) |
| Max drawdown, buy and hold | 21.1% |
| Average trade | -$41 (-0.07%) |
| Average win | $101 |
| Average loss | $226 |
| Largest win | $1,844 |
| Largest loss | $3,943 |
| Time in the market | 13% |
| Commission paid | $35,919 on $100,000 starting capital |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- Starting capital: $100,000.
- Position size: 95% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.02% of trade value on each side.
- Slippage: 1 tick ($0.01) against you on every fill.
- A signal on a bar's close fills at that close.
- Bars: 15-minute bars for SPY, regular session only, 9:30 to 16:00 New York time. Dividends are not added back.
- Short sales are free to borrow, with no borrow fee.
- Taxes are left out.

Source: [vwap-reversion-spy.pine](vwap-reversion-spy.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
