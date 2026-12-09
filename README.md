# Trackingplan MCP

Trackingplan is your digital analytics agent. Connect Claude, ChatGPT, Cursor or your IDE to it and you get an Ask Trackingplan tool. Behind that tool is the whole agent, working from inside the assistant you already use.

The agent sees what your site sent, before any destination touched it: the hits, the dataLayer, the consent and your tag manager's history. It investigates before it answers, and every answer shows the queries behind it.

This repository holds the configuration that MCP clients need to connect. The server itself is hosted by Trackingplan and its code is not here.

## The server

| | |
|---|---|
| Address | `https://mcp.trackingplan.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You sign in with your own Trackingplan account. You don't need an API key. |
| MCP Registry name | `com.trackingplan/mcp` |
| Documentation | https://www.trackingplan.com/docs/mcp-endpoint |

Everyone signs in as themselves and sees exactly what they see in the app.

## Connect

The first time your tool connects, it asks you to sign in through your browser.

### Claude

In Claude, open **Settings** > **Connectors**, add a custom connector and paste the address.

In Claude Code:

```bash
claude mcp add --transport http trackingplan https://mcp.trackingplan.com/mcp
```

### Cursor

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "trackingplan": {
      "url": "https://mcp.trackingplan.com/mcp"
    }
  }
}
```

This repository is also a Cursor plugin: `.cursor-plugin/plugin.json` and `mcp.json`.

### Gemini CLI

```bash
gemini extensions install https://github.com/trackingplan/trackingplan-mcp
```

### Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "trackingplan": {
      "type": "streamableHttp",
      "url": "https://mcp.trackingplan.com/mcp"
    }
  }
}
```

An agent can follow [`llms-install.md`](llms-install.md) to do it for you.

### ChatGPT

In ChatGPT, open **Plugins**, choose **Add** > **Add custom MCP server**, paste the address and keep OAuth as the authentication. Then type `@Trackingplan` in a chat.

### Any other client

Add `https://mcp.trackingplan.com/mcp` as an HTTP MCP server.

## What you can ask

- How many plans do I have?
- Which of my plans is called Spain?
- Which plans get traffic from this website?

You can ask about one plan or about all the plans in your organization. You can also change the plan from your tool: create a draft event, change an event's spec, create custom events and custom metrics, or mute a warning. Nothing changes until you approve it.

## Tools

| Tool | What it does |
|---|---|
| `find_plans` | Lists or searches your plans. Offered when your account can ask about two plans or more. |
| `ask_trackingplan` | Asks the agent a question about the plan's data, or asks it for a chart. It changes nothing. |
| `change_trackingplan` | Asks the agent to change the plan or act on it: event specs, custom events and metrics, warning mutes, reports, a draft fix in your Google Tag Manager. Plan changes wait for your approval. |
| `get_trackingplan_answer` | Fetches the answer of a question that is still running. |
| `read_trackingplan_attachment` | Reads a table or a file attached to an answer. |
| `list_reports` | Lists the plan's reports. |
| `get_report` | Fetches one report with its content. |
| `archive_report` | Archives a report. You can restore it from Trackingplan. |
| `delete_report` | Deletes a report and its versions for good. |
| `display_chart` | Renders a chart from a query the agent ran. |
| `display_map` | Renders a map from a query the agent ran. |

## What is in this repository

| File | For |
|---|---|
| `server.json` | The entry in the official MCP Registry. |
| `.cursor-plugin/plugin.json`, `mcp.json` | The Cursor plugin. |
| `chatgpt-plugin/` | The ChatGPT plugin package for OpenAI's plugin directory: `plugin.json` (listing, review test cases, release notes), `mcp.json` (server and OAuth), a skill and the icons. Zip the folder's contents to submit it. |
| `gemini-extension.json` | The Gemini CLI extension. |
| `llms-install.md` | Install steps for agents such as Cline. |
| `assets/` | The logo. |

## Account and support

You need a Trackingplan account. Paid plans start with a 9-day free trial: https://www.trackingplan.com

Questions: support@trackingplan.com

## License

MIT. It covers the files in this repository, not the Trackingplan service.
