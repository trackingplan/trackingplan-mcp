# Install the Trackingplan MCP server

This file tells an AI agent how to set up the Trackingplan MCP server.

Trackingplan is a remote MCP server. There is nothing to clone, build or run. You only add its address to the client's MCP settings.

## The server

- Address: `https://mcp.trackingplan.com/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth. The user signs in through the browser with a Trackingplan account. There is no API key, so do not ask for one and do not add an `Authorization` header.

## Cline

Add this entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "trackingplan": {
      "type": "streamableHttp",
      "url": "https://mcp.trackingplan.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep the entries that are already in the file.

## After you add it

1. The first time the client connects, it opens the browser so the user can sign in.
2. Check the connection with this question: `How many plans do I have?`

The user needs a Trackingplan account. If they do not have one, send them to https://www.trackingplan.com.

More detail: https://www.trackingplan.com/docs/mcp-endpoint
