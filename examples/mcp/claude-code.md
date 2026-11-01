# Nyria MCP in Claude Code

Open your Nyria strategy, go to the Integration tab and select Show URL. The token is the last part of the MCP server URL.

```sh
export NYRIA_MCP_TOKEN="paste-your-token-here"
claude mcp add --transport http nyria https://api.nyria.io/mcp --header "Authorization: Bearer $NYRIA_MCP_TOKEN"
```

Then ask Claude Code to run `nyria_list_bots`. The strategy should have a Nyria Paper bot and nothing live while you build.
