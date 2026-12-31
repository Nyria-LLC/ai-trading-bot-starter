# AI trading bot starter

Rules, prompts and alert examples for building a TradingView trading bot with Claude Code, Cursor or any AI assistant, tested on paper through Nyria.

[![License: MIT](https://img.shields.io/github/license/Nyria-LLC/ai-trading-bot-starter)](LICENSE)
[![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962FF)](examples/pine)
[![Paper first](https://img.shields.io/badge/paper-first-2ea44f)](SAFETY.md)
[![GitHub stars](https://img.shields.io/github/stars/Nyria-LLC/ai-trading-bot-starter?style=flat)](https://github.com/Nyria-LLC/ai-trading-bot-starter/stargazers)

![The starter's alert example and prompts](docs/demo/demo.gif)

The assistant writes a Pine Script v6 strategy and the alert JSON. Nyria reads the alert and a bot places the order in your own brokerage account: stocks, options up to 4 legs, futures, crypto spot or crypto perps. Alerts can also come from TrendSpider, Discord, Telegram, webhooks or AI agents over MCP. Nothing in this repository places an order.

## Try it in 30 seconds

```sh
git clone https://github.com/Nyria-LLC/ai-trading-bot-starter.git
cd ai-trading-bot-starter
claude
```

No account and no token. Paste the prompt from [prompts/01-pine-strategy.md](prompts/01-pine-strategy.md) and fill in your idea. Claude Code reads [CLAUDE.md](CLAUDE.md) on its own and writes a Pine Script v6 strategy plus the alert message. Cursor reads [.cursor/rules](.cursor/rules). Other tools read [AGENTS.md](AGENTS.md).

## Test it on paper (about 60 seconds more)

Get the token from a free Nyria account: create a strategy, deploy a bot on Nyria Paper, open the Integration tab and select Show URL. The token is the last part of the MCP server URL.

```sh
export NYRIA_MCP_TOKEN="paste-your-token-here"
claude mcp add --transport http nyria https://api.nyria.io/mcp --header "Authorization: Bearer $NYRIA_MCP_TOKEN"
```

Then follow [prompts/03-connect-nyria-mcp.md](prompts/03-connect-nyria-mcp.md) and [prompts/04-paper-trade-first.md](prompts/04-paper-trade-first.md).

## What is inside

| Path | Contents |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Instructions for Claude Code |
| [AGENTS.md](AGENTS.md) | The same rules for Codex and other agents |
| [.cursor/rules](.cursor/rules) | Cursor rules, including Pine Script v6 conventions |
| [prompts/](prompts) | Write the strategy, check the backtest, connect Nyria MCP, paper trade |
| [examples/alerts](examples/alerts) | Alert JSON Nyria reads |
| [examples/pine](examples/pine) | A Pine Script v6 strategy to follow |
| [examples/mcp](examples/mcp) | Client config for Claude Code and Cursor |
| [SAFETY.md](SAFETY.md) | Safety notes |

## An alert

```json
{
  "action": "OPEN",
  "instrument": "SPY",
  "direction": "LONG"
}
```

A ticker, an action and a side are enough. Size comes from the bot, and `CLOSE` closes the position. Check any alert in the [Nyria alert tester](https://nyria.io/tools/alert-tester) before it goes near a bot.

## Rules the assistant follows

- Paper first, on a Nyria Paper bot.
- Preview an alert before sending one, and send only when you ask.
- No code that submits orders to a broker.
- Tokens stay in environment variables.
- No statements about what a strategy will earn.

## Guides

Paper trading, from the two ways the starter sends alerts:

- [TradingView alerts to Nyria Paper](https://nyria.io/automate/tradingview-to-paper)
- [AI agent to Nyria Paper with MCP](https://nyria.io/automate/mcp-to-paper)
- [ChatGPT trading bot guide](https://nyria.io/guides/chatgpt-trading-bot)

## Learn more

- [Connect an AI agent to Nyria (MCP)](https://docs.nyria.io/alerts/mcp)
- [Nyria MCP server on GitHub](https://github.com/Nyria-LLC/nyria-mcp)
- [Webhook payload reference](https://docs.nyria.io/webhook-reference)
- [TradingView alert examples that Nyria reads](https://github.com/Nyria-LLC/trading-alert-examples)
- [Paper trading on Nyria](https://docs.nyria.io/paper-trading)
- [Crypto bot platform with minimal fees](https://nyria.io/guides/nyria-crypto-bot-platform-minimal-fees): run a crypto bot script through Nyria; plans follow your total entry allocation, with no per-bot fees
- [Nyria MCP page](https://nyria.io/signals/mcp)

Paper is free. Live trading from $15 a month. Nyria is software, not a broker-dealer or an adviser, and trading involves risk of loss.

## License

[MIT](LICENSE)
