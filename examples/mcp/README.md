# Connect Nyria MCP

Nyria hosts an MCP server at `https://api.nyria.io/mcp`. Each strategy has its own token, sent as a bearer header. Keep it in an environment variable, never in a file you commit.

- [Claude Code](claude-code.md)
- [Cursor](cursor-mcp.json): copy to `.cursor/mcp.json` and set `NYRIA_MCP_TOKEN` in the environment Cursor starts from.
- Other clients: [Connect an AI agent to Nyria](https://docs.nyria.io/alerts/mcp) lists the steps for Claude, ChatGPT and Cursor.

Tools the server offers: `nyria_preview_alert`, `nyria_send_alert`, `nyria_list_bots`, `nyria_recent_orders`, `nyria_order_status`, `nyria_positions` and `nyria_strategy_info`.
