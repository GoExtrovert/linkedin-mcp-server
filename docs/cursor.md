# Connect GoExtrovert to Cursor (Grok Build)

Use the [GoExtrovert LinkedIn MCP server](https://www.goextrovert.com/ai-agents/linkedin-mcp-server) inside Cursor (also available as Grok Build) to search B2B prospects, review LinkedIn comment queues, draft DM replies, and manage campaigns from your editor or terminal.

- **Server URL:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (browser sign-in, no API key)

## Cursor / Grok Build App

1. Open `~/.cursor/mcp.json` (or create it) and add `goextrovert` inside `mcpServers`:

```json
{
  "mcpServers": {
    "goextrovert": {
      "url": "https://mcp.goextrovert.com"
    }
  }
}
```

If the file already lists other MCP servers, merge only the `goextrovert` block into `mcpServers`.

2. Save the file and restart Cursor / Grok Build.
3. Open **Customize** (or **Settings -> MCP**) and turn on `goextrovert`.
4. Follow the sign-in prompt, complete OAuth in your browser, and click **Allow**.

## Terminal CLI (`grok`)

```bash
grok mcp add --transport http goextrovert https://mcp.goextrovert.com
```

Run `grok`, type `/mcps`, select `goextrovert`, and press `i` to complete browser OAuth sign-in.

## Verify the connection

Open a new agent chat and ask:

```text
Check my GoExtrovert connection. Look at my account, tell me what is ready or waiting for me, and suggest the next step.
```

## Example prompts

- `Show me my active GoExtrovert campaigns and saved voices.`
- `Find founders at US SaaS companies with 1 to 10 employees. Preview results only; do not import.`
- `Show me the comments waiting for approval in GoExtrovert without approving anything.`

## Troubleshooting

If tools do not appear, check that your team policy allows remote MCP servers, restart the editor after editing `~/.cursor/mcp.json`, and start a new agent chat. Full reference: [GoExtrovert MCP Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp).
