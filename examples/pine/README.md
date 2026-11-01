# Pine Script v6 example

`ema-cross-strategy.pine` is a long-only strategy with one entry and one exit. It shows the shape the AI should follow: a `strategy()` script, `//@version=6`, and orders that TradingView turns into alerts.

1. Paste the script into the Pine Editor and add it to a chart.
2. Press Alt+A. Set Condition to the strategy and choose "Order fills only".
3. Paste `../alerts/tradingview-strategy-message.json` into Message.
4. Tick Webhook URL under Notifications and paste your Nyria strategy's webhook URL.

Webhook alerts need a paid TradingView plan with two-factor sign-in on. For a script that writes the whole message itself, see the open-source [Nyria Alert Builder](https://github.com/Nyria-LLC/trading-alert-automation/blob/main/examples/tradingview/nyria-alert-builder.pine).
