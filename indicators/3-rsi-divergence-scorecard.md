# RSI Divergence Scorecard

This indicator finds regular and hidden RSI divergences and scores each one a fixed number of bars later, so you can see how each type has played out on your chart.

WHAT IT SHOWS
- RSI (default length 14) with 70/50/30 guides.
- Divergence lines drawn on RSI between the two pivots: solid for regular, dashed for hidden.
- Labels on the bar where each divergence is confirmed, not on the pivot bar, so nothing is placed in the past after the fact.
- A scorecard for bull, bear, hidden bull and hidden bear: signals found, signals scored, the share where price moved in the signal's direction after N bars, and the average move in that direction.

HOW IT WORKS
Pivots are found on RSI with ta.pivotlow and ta.pivothigh (left and right bar counts are inputs). Each new RSI pivot is compared with the previous pivot of the same kind when the gap between them is within the minimum and maximum bar inputs:
- Regular bullish: price makes a lower low while RSI makes a higher low.
- Hidden bullish: price makes a higher low while RSI makes a lower low.
- Regular bearish: price makes a higher high while RSI makes a lower high.
- Hidden bearish: price makes a lower high while RSI makes a higher high.
A signal is recorded at the close of the bar where the pivot is confirmed (pivot plus right bars). N bars later (default 20) it is scored as right if price moved in the signal's direction from that close. The average move is in percent and signed so that positive means the signal's direction.

HOW TO USE IT
- Check the scorecard for the symbol and timeframe you trade before acting on a divergence. A type with a low hit rate or a negative average move has not helped here.
- Raise "Pivot bars right" for fewer, better-confirmed signals; lower it for earlier ones.
- Alerts are included for each divergence type.

WHY IT IS DIFFERENT
Divergence scripts usually stop at drawing lines. This one keeps a record of each signal from the bar it became known, so you can tell which divergence types deserve attention on a given market.

LIMITATIONS
- Signals appear "Pivot bars right" bars after the pivot, by design, and that delay is part of the score.
- The score uses one fixed horizon and close-to-close moves, with no stops, targets or costs. It describes past bars and is not a backtest of a trading system.
- Signals in the last N bars are not scored yet.
