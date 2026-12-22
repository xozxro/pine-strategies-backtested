# Expected Move Bands with Hit Rate

This indicator projects the expected move for the next day or week from the prior close and keeps score of how often price actually finished inside it.

WHAT IT SHOWS
- Upper and lower expected-move lines around the prior period's close, plus optional half-move lines.
- Optional lines for a call wall, put wall and gamma flip level that you enter from your own options data.
- A table: the current move in price and percent, periods scored, the share of periods that closed inside the band, touched the upper or lower line, or closed above or below it, and the inside rate a normal distribution predicts for your band width.

HOW IT WORKS
At the start of each day (or week) the band anchors on the previous period's last close. Volatility comes from one of two sources:
- Historical: the standard deviation of close-to-close log returns over the last N completed periods (default 20).
- Manual IV: an annual implied volatility you enter, scaled by the square root of 1/252 for a day or 5/252 for a week.
The move is anchor x volatility x band width (default 1 standard deviation). When a period ends it is scored on its final close and on its highest high and lowest low.

HOW TO USE IT
- Use it on intraday charts to see where today's or this week's range sits against what volatility implied.
- Compare "Closed inside" with the normal-curve figure. A lower rate means this market moved more than its volatility suggested (fat tails). A higher rate means it was calmer.
- If you track options levels, enter them yourself. The script does not fetch options data.
- Alerts are included for a close above the upper line and below the lower line.

WHY IT IS DIFFERENT
Expected-move lines are common. Checking them against what actually happened on the same chart is not. The table turns the band into a measured hit rate you can compare with theory.

LIMITATIONS
- Historical mode needs 5 returns (6 completed periods) before the band appears.
- The anchor is the chart's last bar of the previous period, so extended-hours charts anchor on the after-hours close.
- Stats cover the loaded history only and are not a forecast.
