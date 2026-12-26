# Agent instructions

This repository is a starter for building a trading bot with an AI coding assistant. The assistant writes Pine Script v6 and alert JSON for TradingView and Nyria. It never places orders itself.

## Rules for every agent

- Paper first. Run new strategies on a Nyria Paper bot before any broker account.
- Do not call `nyria_send_alert` unless the user asked for a send in the current message and every bot on the strategy is paper (`nyria_list_bots`).
- Call `nyria_preview_alert` before any send.
- Do not write code that submits orders to a broker.
- Never commit or print a token, API key or webhook URL. Read the token from `NYRIA_MCP_TOKEN`.
- Do not state or imply what a strategy will earn.
- Say "alert", not "signal".

## Where things are

| Path | Contents |
|---|---|
| `prompts/` | Four prompts: write the strategy, check the backtest, connect Nyria MCP, paper trade |
| `examples/alerts/` | Alert JSON Nyria reads. Copy a shape, change ticker, direction and price |
| `examples/pine/` | A Pine Script v6 strategy to follow |
| `examples/mcp/` | Client config for Claude Code and Cursor |
| `SAFETY.md` | Safety notes |

## Alert facts

- Needs a ticker and an action. `OPEN` or `CLOSE` with `LONG` or `SHORT` states the side. `buy` and `sell` also work.
- Size comes from the bot. Market and limit orders only. `CLOSE` closes the whole position. With Allow trims on, a percent or quantity closes part. Spreads close in full.
- Reference: https://docs.nyria.io/webhook-reference and https://docs.nyria.io/alerts/mcp
