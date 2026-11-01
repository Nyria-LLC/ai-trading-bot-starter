# Prompt 1: write a Pine Script v6 strategy

Paste this into Claude Code, Cursor or any AI assistant. Fill in the brackets.

```
Write a TradingView Pine Script v6 strategy.

Idea: [describe the entry and exit rules in plain words]
Ticker and timeframe: [for example SPY, 1 hour]
Direction: [long only, short only, or both]

Requirements:
- First line //@version=6, then strategy(...), not indicator(...).
- Entries use strategy.entry and exits use strategy.close, so each order becomes one alert.
- Inputs for every number in the rules, using input.int or input.float.
- Plot the lines the rules use.
- No order size in the script logic. The bot that receives the alert sets the size.
- Follow examples/pine/ema-cross-strategy.pine.

After the script, give me:
1. The alert message to paste into TradingView, taken from examples/alerts/tradingview-strategy-message.json.
2. Two sentences on what the strategy does. Say nothing about how it will perform.
```

What good looks like: one file, compiles in the Pine Editor, one entry rule and one exit rule you can say out loud.

Next: [02-backtest-checklist.md](02-backtest-checklist.md)
