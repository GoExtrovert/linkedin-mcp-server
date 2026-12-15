# Connect GoExtrovert to Codex (CLI, Desktop, and IDE)

Connect Codex to the [GoExtrovert LinkedIn MCP server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) to run B2B lead searches, review LinkedIn comment queues, draft DM replies, and manage campaigns from your terminal or editor.

- **Server URL:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (browser sign-in, no API key)

The Codex CLI, Codex IDE extension, and ChatGPT desktop app share MCP server settings.

## Codex CLI

1. Add the remote server in your terminal:

```bash
codex mcp add goextrovert --url https://mcp.goextrovert.com
```

2. Run browser OAuth sign-in (skip if sign-in already opened):

```bash
codex mcp login goextrovert
```

3. Complete sign-in in your browser and click **Allow**.
4. Check the status with `codex mcp list` (or `/mcp` inside Codex).

## Codex IDE Extension and ChatGPT Desktop App

1. Open MCP settings:
   - **Codex IDE extension:** gear menu -> **MCP servers -> Add server**
   - **ChatGPT desktop app:** **Settings -> MCP servers -> Add server**
2. Name the server `goextrovert`, select **Streamable HTTP**, paste `https://mcp.goextrovert.com` as the server URL, and leave optional fields empty.
3. Click **Save**, restart the app or extension, then click **Authenticate** next to `goextrovert`.
4. Finish OAuth sign-in in the browser and click **Allow**.

## Verify the connection

Start a new Codex session and send:

```text
Check my GoExtrovert connection. Look at my account, tell me what is ready or waiting for me, and suggest the next step.
```

## Example prompts

- `Show me my active GoExtrovert campaigns.`
- `Show me everything waiting for approval across all my campaigns. Do not approve anything.`
- `Draft a short reply to the latest DM from Anna and show it to me before sending.`

## Troubleshooting

Run `codex mcp list` or `/mcp` to confirm `goextrovert` is authenticated, and start a fresh session after connecting so newly enabled tools load cleanly. Full reference: [GoExtrovert MCP Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp).
