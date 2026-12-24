# VWAP Reversion Backtest on NQ

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJWV0FQIHJldmVyc2lvbiwgTlEiLCBvdmVybGF5ID0gdHJ1ZSwgaW5pdGlhbF9jYXBpdGFsID0gMTAwMDAwLCBkZWZhdWx0X3F0eV90eXBlID0gc3RyYXRlZ3kuZml4ZWQsIGRlZmF1bHRfcXR5X3ZhbHVlID0gMSwgbWFyZ2luX2xvbmcgPSA1LCBtYXJnaW5fc2hvcnQgPSA1LCBjb21taXNzaW9uX3R5cGUgPSBzdHJhdGVneS5jb21taXNzaW9uLmNhc2hfcGVyX2NvbnRyYWN0LCBjb21taXNzaW9uX3ZhbHVlID0gMi41LCBzbGlwcGFnZSA9IDEpCgptdWx0ICAgID0gaW5wdXQuZmxvYXQoMi4wLCAiQmFuZCB3aWR0aCwgaW4gc3RhbmRhcmQgZGV2aWF0aW9ucyIsIG1pbnZhbCA9IDAuNSwgc3RlcCA9IDAuNSkKc3RvcEF0ciA9IGlucHV0LmZsb2F0KDIuMCwgIlN0b3AsIGluIEFUUnMiLCBtaW52YWwgPSAwLjUsIHN0ZXAgPSAwLjUpCgptaW5zICAgICAgID0gaG91ciAqIDYwICsgbWludXRlCmluUnRoICAgICAgPSBtaW5zID49IDU3MCBhbmQgbWlucyA8IDk2MApuZXdTZXNzaW9uID0gaW5SdGggYW5kIG1pbnMgPT0gNTcwClt2dywgaGksIGxvXSA9IHRhLnZ3YXAoaGxjMywgbmV3U2Vzc2lvbiwgbXVsdCkKYXRyID0gdGEuYXRyKDE0KQoKdmFyIGZsb2F0IHJpc2tQdHMgPSBuYQpjYW5UcmFkZSA9IGluUnRoIGFuZCBtaW5zID49IDYwMCBhbmQgbWlucyA8IDkzMCBhbmQgbm90IG5hKGhpKQoKaWYgY2FuVHJhZGUgYW5kIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPT0gMAogICAgaWYgY2xvc2UgPCBsbwogICAgICAgIHJpc2tQdHMgOj0gc3RvcEF0ciAqIGF0cgogICAgICAgIHN0cmF0ZWd5LmVudHJ5KCJMb25nIiwgc3RyYXRlZ3kubG9uZykKICAgIGlmIGNsb3NlID4gaGkKICAgICAgICByaXNrUHRzIDo9IHN0b3BBdHIgKiBhdHIKICAgICAgICBzdHJhdGVneS5lbnRyeSgiU2hvcnQiLCBzdHJhdGVneS5zaG9ydCkKaWYgc3RyYXRlZ3kucG9zaXRpb25fc2l6ZSA-IDAKICAgIHN0cmF0ZWd5LmV4aXQoIkV4aXQgbG9uZyIsICJMb25nIiwgc3RvcCA9IHN0cmF0ZWd5LnBvc2l0aW9uX2F2Z19wcmljZSAtIHJpc2tQdHMsIGxpbWl0ID0gdncpCmlmIHN0cmF0ZWd5LnBvc2l0aW9uX3NpemUgPCAwCiAgICBzdHJhdGVneS5leGl0KCJFeGl0IHNob3J0IiwgIlNob3J0Iiwgc3RvcCA9IHN0cmF0ZWd5LnBvc2l0aW9uX2F2Z19wcmljZSArIHJpc2tQdHMsIGxpbWl0ID0gdncpCmlmIGluUnRoIGFuZCBtaW5zID49IDkzMAogICAgc3RyYXRlZ3kuY2FuY2VsX2FsbCgpCiAgICBzdHJhdGVneS5jbG9zZV9hbGwoKQoKcGxvdChpblJ0aCA_IHZ3IDogbmEsICJWV0FQIiwgY29sb3IgPSBjb2xvci5vcmFuZ2UsIHN0eWxlID0gcGxvdC5zdHlsZV9saW5lYnIpCnBsb3QoaW5SdGggPyBoaSA6IG5hLCAiVXBwZXIgYmFuZCIsIGNvbG9yID0gY29sb3IuZ3JheSwgc3R5bGUgPSBwbG90LnN0eWxlX2xpbmVicikKcGxvdChpblJ0aCA_IGxvIDogbmEsICJMb3dlciBiYW5kIiwgY29sb3IgPSBjb2xvci5ncmF5LCBzdHlsZSA9IHBsb3Quc3R5bGVfbGluZWJyKQo&symbol=NQ&tf=15m&ref=gh-study-vwap-reversion-nq-backtest)**: no account needed.
**[Read the full study](https://sidechair.trading/vwap-reversion-nq-backtest?ref=gh-study-vwap-reversion-nq-backtest)**: trades, years and limits.

Fading two standard deviation VWAP bands on NQ, Oct 19 to Dec 16, 2026: 70 trades, 57% winners, -0.13 average R, 39.2% max drawdown after costs. Average R was negative after costs. Buy and hold returned -10.0% over the window. Hypothetical results.

## Rules

- VWAP and its two standard deviation bands restart at the 9:30 Eastern open.
- From 10:00 to 15:30, buy the next open after a close under the lower band, sell short after a close over the upper band.
- Exit at the VWAP line, or at a stop two ATRs (14 bars) from the entry. Anything open is closed at the 15:45 bar's open.

## Results: NQ, 15m bars

| Measure | Result |
|---|---|
| Trades | 70 |
| Win rate | 57% |
| Avg R | -0.134 |
| Profit factor | 0.67 |
| Net | -32.1% |
| Max drawdown | 39.2% |
| Buy and hold | -10.0% |

Figures from the study page, updated December 17, 2026.

## Costs and assumptions

- $2.50 commission per contract on each side and 1 tick (0.25 points, $5.00) of slippage on each fill, 1 contract.

Source: [vwap-reversion-nq-backtest.pine](vwap-reversion-nq-backtest.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
