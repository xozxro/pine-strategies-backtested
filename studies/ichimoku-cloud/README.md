# Ichimoku cloud trend on QQQ: backtest results

**[Run it in your browser](https://sidechair.trading/pine?insert=Ly9AdmVyc2lvbj02CnN0cmF0ZWd5KCJJY2hpbW9rdSBjbG91ZCB0cmVuZCIsIG92ZXJsYXkgPSB0cnVlLCBpbml0aWFsX2NhcGl0YWwgPSAxMDAwMCwgZGVmYXVsdF9xdHlfdHlwZSA9IHN0cmF0ZWd5LnBlcmNlbnRfb2ZfZXF1aXR5LCBkZWZhdWx0X3F0eV92YWx1ZSA9IDEwMCwgY29tbWlzc2lvbl90eXBlID0gc3RyYXRlZ3kuY29tbWlzc2lvbi5wZXJjZW50LCBjb21taXNzaW9uX3ZhbHVlID0gMC4wNSwgc2xpcHBhZ2UgPSAyKQovLyBMb25nIG9ubHkuIEJ1eSB3aGVuIHRoZSBjbG9zZSBpcyBhYm92ZSB0aGUgY2xvdWQgYW5kIHRoZSBUZW5rYW4gaXMgYWJvdmUgdGhlIEtpanVuLgovLyBTZWxsIHdoZW4gdGhlIGNsb3NlIGRyb3BzIGJlbG93IHRoZSBLaWp1bi4KZG9uY2hpYW5NaWQobGVuKSA9PiAodGEuaGlnaGVzdChoaWdoLCBsZW4pICsgdGEubG93ZXN0KGxvdywgbGVuKSkgLyAyCnRlbmthbiA9IGRvbmNoaWFuTWlkKDkpCmtpanVuID0gZG9uY2hpYW5NaWQoMjYpCnNwYW5BID0gKHRlbmthblsyNl0gKyBraWp1blsyNl0pIC8gMgpzcGFuQiA9IGRvbmNoaWFuTWlkKDUyKVsyNl0KY2xvdWRUb3AgPSBtYXRoLm1heChzcGFuQSwgc3BhbkIpCnBsb3Qoa2lqdW4sIGNvbG9yID0gY29sb3Iub3JhbmdlKQpwbG90KGNsb3VkVG9wLCBjb2xvciA9IGNvbG9yLnRlYWwpCmlmIGNsb3NlID4gY2xvdWRUb3AgYW5kIHRlbmthbiA-IGtpanVuCiAgICBzdHJhdGVneS5lbnRyeSgiTG9uZyIsIHN0cmF0ZWd5LmxvbmcpCmlmIGNsb3NlIDwga2lqdW4KICAgIHN0cmF0ZWd5LmNsb3NlKCJMb25nIikK&symbol=QQQ&tf=1D&ref=gh-study-ichimoku-cloud)**: no account needed.

## Rules

Long only. Buy when the close is above the cloud and the Tenkan is above the Kijun. Sell when the close drops below the Kijun.

Orders fill at the next bar's open. One position, the whole account.

## Results: QQQ, 1D bars

Dec 27, 2016 to Dec 24, 2026.

| Measure | Result |
|---|---|
| Return | +129.7% |
| Buy and hold | +466.8% |
| Trades | 105 |
| Win rate | 43.81% |
| Profit factor | 1.811 |
| Max drawdown | 21.39% |

Read Dec 24, 16:14 UTC, with that day's bar still open. Return counts any open trade.

## Costs and assumptions

- Account: $10,000, 100% of equity on each entry. No leverage, no pyramiding.
- Commission: 0.05% of trade value on each side.
- Slippage: 2 ticks on every fill.
- Bars: daily QQQ bars, split-adjusted. Dividends are not added back.
- Taxes are left out.

Source: [ichimoku-cloud.pine](ichimoku-cloud.pine). [All strategies](../../README.md).

Past results don't predict future ones. This is education, not advice.
