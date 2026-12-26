# Alert JSON

Every file here is an alert Nyria reads. The AI assistant copies one of these shapes and changes only the ticker, direction and price.

| File | What it does |
|---|---|
| `minimal.json` | The smallest valid alert: a ticker and `buy` or `sell`. |
| `open-long.json`, `open-short.json` | Open a position and state the side. |
| `close-long.json` | Close the whole open position. |
| `limit-entry.json` | Rest a limit order at `price`. |
| `option-call.json` | One option leg, for a strategy set to "Provided in alert". |
| `tradingview-strategy-message.json` | Paste into a TradingView alert's Message box. TradingView fills the `{{placeholders}}`. |
| `plain-text.txt` | Plain text works too. |

Rules the AI must keep:

- An alert never sets the order size. The bot's settings do, and a `quantity` or `notional` key never sets a bot's size.
- Nyria places market and limit orders only. No stop or target goes in an alert. Exits are alerts of their own.
- `CLOSE` closes the whole position. With Allow trims on, a percent or quantity closes part. Spreads close in full.
- Check any alert in the [alert tester](https://nyria.io/tools/alert-tester) before it goes near a bot.
- Field reference: [Nyria webhook payload reference](https://docs.nyria.io/webhook-reference).
