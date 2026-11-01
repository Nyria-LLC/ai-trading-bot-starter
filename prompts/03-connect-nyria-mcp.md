# Prompt 3: connect Nyria MCP

Nyria runs an MCP server your AI assistant can use to preview alerts, send them and read back orders. It needs a free Nyria account, a strategy and a Nyria Paper bot.

1. In Nyria, create a strategy and deploy a bot on Nyria Paper.
2. Open the strategy, go to the Integration tab and select Show URL. The token is the last part of the MCP server URL.
3. Put it in your environment, not in a file:

```sh
export NYRIA_MCP_TOKEN="paste-your-token-here"
```

4. Connect your client:
   - Claude Code: [examples/mcp/claude-code.md](../examples/mcp/claude-code.md)
   - Cursor: [examples/mcp/cursor-mcp.json](../examples/mcp/cursor-mcp.json)
   - Claude, ChatGPT and others: [Nyria MCP docs](https://docs.nyria.io/alerts/mcp)

5. Paste this to check the connection:

```
Use the nyria MCP server. Run nyria_list_bots and nyria_strategy_info. Tell me each bot's broker, whether it is paper or live, and its status. Do not send any alert.
```

Stop here if any bot is live. Move the strategy's live bots to another strategy, or build on a new strategy that has only a paper bot.

Tools the server offers:

| Tool | What it does |
|---|---|
| `nyria_preview_alert` | Shows how Nyria reads an alert. Places nothing. |
| `nyria_send_alert` | Sends an alert to every active bot on the strategy. Live bots place real orders. |
| `nyria_list_bots` | Lists the bots with broker, paper or live, and status. |
| `nyria_recent_orders` | Recent orders on the strategy. |
| `nyria_order_status` | One order by its `order_id`, with fill status. |
| `nyria_positions` | Open positions on each account with a bot on the strategy. |
| `nyria_strategy_info` | The strategy's name, status and active bot count. |

Next: [04-paper-trade-first.md](04-paper-trade-first.md)
