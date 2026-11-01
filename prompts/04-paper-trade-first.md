# Prompt 4: paper trade first

Run the strategy against Nyria Paper, a free simulated broker with no card and no time limit. The goal is to see that alerts are read the way you meant, not to see a result.

```
Use the nyria MCP server on my paper strategy.

1. Run nyria_list_bots. Stop if any bot is live.
2. Take examples/alerts/open-long.json, set the instrument to [TICKER], and run nyria_preview_alert on it. Show me how Nyria read it.
3. Wait for my go. Then run nyria_send_alert with the same alert.
4. Run nyria_order_status with the returned order_id and nyria_positions. Tell me the status, the filled quantity and the position.
5. Do the same with examples/alerts/close-long.json.

Send nothing I did not approve in this message.
```

Then let the TradingView alert fire on its own for a few sessions. For each order, compare the bot's Logs tab with the alert that caused it. Look for:

- Doubled alerts and missed alerts.
- A reading that differs from what you meant.
- Alerts refused for a ticker or direction the strategy does not allow.

A paper fill shows an alert was read and routed. It does not predict how a live fill would go.

Only move to a live bot when the logs match your intent. Start with a small budget per entry, and read the [risk disclosure](https://docs.nyria.io/risk-disclosure) first. See [SAFETY.md](../SAFETY.md).
