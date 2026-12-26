# Backtest results, open data

78 strategy backtests in one CSV, losers included.
Each row has the rules, the market, the window and the result.
Each row links to the page with the script and the full report.

**File:** [sidechair-backtest-results.csv](sidechair-backtest-results.csv) · 78 rows · 19 columns · CC BY 4.0

Browse them on the site: [all strategy backtests](https://sidechair.trading/backtests?ref=gh-data).

## What's inside

| set | rows | what it is |
|---|---|---|
| `study` | 8 | Long-form studies: RSI(2), golden cross, gap fill, London breakout and four more. |
| `backtest` | 15 | Classic rules on one market each. Ten start in January 2007. |
| `matrix` | 30 | Six strategies on five markets: SPY, QQQ, ES, GC and BTC. |
| `five-markets` | 25 | Five strategies on five markets: SPY, QQQ, IWM, GLD and BTC. |

13 markets: SPY, QQQ, IWM, GLD, USO, XLE, MSFT, JPM, ES, NQ, GC, BTC and EURUSD.
68 runs use daily bars. Ten are intraday.

## What the numbers say

- 69 of 78 made money after costs.
- 16 beat buy and hold on the same market and window.
- The nine losers are in the file, with the same detail.

## Load it

```python
import pandas as pd

url = "https://raw.githubusercontent.com/xozxro/pine-strategies-backtested/main/data/sidechair-backtest-results.csv"
df = pd.read_csv(url)
print(df[df.net_return_pct > df.buy_hold_return_pct][["strategy", "net_return_pct", "buy_hold_return_pct"]])
```

## Columns

| column | meaning |
|---|---|
| `study_id` | Short name of the run. `set` plus `study_id` is the unique key. |
| `set` | `study`, `backtest`, `matrix` or `five-markets`. |
| `strategy` | Strategy name and market. |
| `rules` | Entry, exit and sizing rules in plain words. |
| `symbol` | Market tested. |
| `timeframe` | Bar size: `1D`, `1h`, `15m` or `5m`. |
| `window_start` | Date of the first bar, UTC. |
| `window_end` | Date of the last bar, UTC. |
| `bars` | Number of bars in the window. |
| `initial_capital` | Starting account, in dollars. |
| `costs` | Commission, slippage and position size used. |
| `trades` | Number of trades. |
| `win_rate_pct` | Share of trades that made money, in percent. |
| `profit_factor` | Gross profit divided by gross loss. |
| `net_return_pct` | Net profit after costs, as a percent of starting capital. |
| `max_drawdown_pct` | Biggest fall from the closed-trade peak. Open profit given back isn't counted. |
| `buy_hold_return_pct` | Return from holding the same market over the same window. |
| `run_date` | Day the backtest ran. |
| `source_page` | Page with the script and the full report. |

## Method

1. Every strategy is a Pine Script v6 script, printed on its page.
2. The Sidechair Pine engine ran it on Sidechair's own market data.
3. Market orders fill at the next bar's open. Stops and limits fill at their price.
4. Costs are on in every run. The `costs` column has the exact terms.
5. Nothing is hand-edited. The file is built straight from the stored runs.

## Limits

- These are hypothetical results on past data. They don't predict future results.
- Some intraday runs cover only two months. Check `window_start` before you compare.
- A different market or window will give different numbers.
- This is education, not advice.

## Licence

The data in this folder is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Use it, share it and change it, for any purpose.
Credit Sidechair and link back.
The scripts elsewhere in this repo keep their own licences.

## How to cite

Plain text:

> Sidechair (2026). *Backtest results, open data: 78 strategy backtests* [Data set]. https://github.com/xozxro/pine-strategies-backtested/tree/main/data

BibTeX:

```bibtex
@misc{sidechair2026backtests,
  author       = {Sidechair},
  title        = {Backtest results, open data: 78 strategy backtests},
  year         = {2026},
  howpublished = {\url{https://github.com/xozxro/pine-strategies-backtested/tree/main/data}},
  note         = {CC BY 4.0}
}
```

Citing one figure? Link the row's `source_page`.
A short credit works too: "Data: [Sidechair](https://sidechair.trading/backtests?ref=gh-data), CC BY 4.0."
