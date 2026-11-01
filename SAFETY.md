# Safety notes

- Paper first. Nyria Paper is free and has no time limit. Run every new strategy there before a broker account.
- Nothing in this repository says how any strategy will perform. A backtest describes the past, and an automated order can lose money.
- This repository holds no code that places orders. Orders come from Nyria bots that read alerts you send.
- `nyria_send_alert` places real orders when a live bot is on the strategy. Keep paper and live bots on separate strategies while you build.
- Your MCP token and webhook URL work like passwords. Anyone who has one can send alerts to your strategy. Keep them in environment variables, out of commits, chats and screenshots. Rotate the token from the strategy's Integration tab if it leaks.
- Review every line an AI writes before it touches an alert. Models make mistakes in Pine Script and in alert JSON.
- Nyria is software. It is not a broker-dealer or an adviser, it never holds or moves your money, and trading involves risk of loss. Read the [risk disclosure](https://docs.nyria.io/risk-disclosure).
