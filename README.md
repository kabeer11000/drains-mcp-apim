Drains MCP server. Lets Claude Desktop, Claude Code, or any other MCP-compatible agent read and write your drains directly.

This runs locally on your own machine as a small process the agent starts itself — it is not something you deploy to a server. It just makes HTTP calls to your Drains deployment using a personal API token, the same way a browser tab would. `npx` fetches it straight from this repo on first run, no install step, no cloning.

Setup:

1. In Drains app, open the key icon in the sidebar and create an API token — it shows you a ready-to-copy config block for this exact step.
2. Add it to your MCP client's config. For Claude Desktop, that's `claude_desktop_config.json`; for Claude Code, `.claude/settings.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "drains": {
      "command": "npx",
      "args": ["-y", "github:drains-dev/mcp"],
      "env": {
        "DRAINS_API_URL": "https://your-deployment.example.com",
        "DRAINS_API_TOKEN": "the token you created above"
      }
    }
  }
}
```

3. Restart the client. It will list drains, read and post entries, invite members, and trigger AI summaries on your behalf, with the same access as signing in yourself — except it can only edit or delete entries it (or your own account) originally created.

Regenerate or revoke the token from the Drains API Tokens dialog at any time; revoking it immediately cuts the agent off.

## Behind Azure API Management (this fork)

This fork adds one optional setting, `DRAINS_APIM_KEY`, for a Drains deployment published through an Azure API Management gateway. When it is set, every call also sends the gateway's subscription key in the `Ocp-Apim-Subscription-Key` header. When it is not set, the server behaves exactly like the original.

```json
{
  "mcpServers": {
    "drains-azure": {
      "command": "npx",
      "args": ["-y", "github:kabeer11000/drains-mcp-apim"],
      "env": {
        "DRAINS_API_URL": "https://<gateway>.azure-api.net/agent",
        "DRAINS_API_TOKEN": "a drains API token from that deployment",
        "DRAINS_APIM_KEY": "your API Management subscription key"
      }
    }
  }
}
```

The gateway checks the key and applies that subscription's rate limit before the call reaches Drains; the Drains API token still decides what the agent may read or write. A missing or wrong key comes back as an error from the gateway (401), and going over the limit as a rate-limit error (429).
