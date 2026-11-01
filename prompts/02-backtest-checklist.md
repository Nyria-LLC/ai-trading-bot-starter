# Prompt 2: backtest checklist

A Strategy Tester number describes the past. It does not predict anything. Ask the AI to audit the script against this list before you read any result.

```
Audit this Pine Script v6 strategy for backtest problems. Answer each item yes or no, with the line number, and propose a fix for every no.

1. Does any condition use future data (request.security without lookahead handling, or values from a bar that has not closed)?
2. Do orders fill on the next bar open, or does the script assume a fill at a price it could not have seen?
3. Are commission and slippage set in strategy() to values that match the broker and the ticker?
4. Is the test range long enough to include more than one market regime, and does it hold at least 100 trades?
5. Is the number of tuned inputs small compared with the number of trades?
6. Does the strategy hold up when each input moves a little in both directions?
7. Is there a stretch of data the inputs were never tuned on?
8. Does the script repaint, so that an alert fires on a bar that later changes?
9. Does the order size come from the strategy settings only, with no hard-coded share count?

Do not summarise how well the strategy did. List problems only.
```

Also check by hand:

- Read the List of Trades tab, not just the summary. Look at the largest loss and the longest gap between trades.
- Fire each alert once on a Nyria Paper bot before trusting the script. Compare the order on the bot's log with the Strategy Tester trade it should match.

Next: [03-connect-nyria-mcp.md](03-connect-nyria-mcp.md)
