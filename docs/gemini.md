# Connect GoExtrovert to Gemini and Gemini CLI

Connect Google Gemini or Gemini CLI to your LinkedIn outreach workspace through [GoExtrovert for Gemini](https://www.goextrovert.com/ai-agents/gemini-linkedin). GoExtrovert runs your campaigns and comment pacing in the cloud while you search buyers, review drafts, and reply to DMs from Gemini.

- **Server URL:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (browser sign-in, no API key)

## Gemini CLI

Add the remote MCP server from your terminal:

```bash
gemini mcp add --transport http --scope user goextrovert https://mcp.goextrovert.com
```

Then start `gemini` and authenticate:

```text
/mcp auth goextrovert
```

Complete sign-in in your browser and click **Allow**. Run `/mcp list` inside Gemini CLI to confirm `goextrovert` is connected.

## Gemini Web and Mobile

Custom MCP apps on Gemini web currently require a personal Google Account in the US (age 18+) with Gemini History enabled. Once connected on the web, GoExtrovert also works in the Gemini mobile app.

1. On `gemini.google.com`, open **Settings -> Connected Apps**.
2. Under **Custom apps**, click **Add a custom app**.
3. Paste `https://mcp.goextrovert.com` as the MCP server URL, leave **Advanced features** empty, and click **Next**.
4. Complete OAuth sign-in in the browser and click **Allow**.
5. Start a new chat and mention `@GoExtrovert`.

## Verify the connection

Start a new chat (or session) and send:

```text
@GoExtrovert Check my GoExtrovert connection. Look at my account, tell me what is ready or waiting for me, and suggest the next step.
```

## Example prompts

- `@GoExtrovert Show me my active campaigns and saved voices.`
- `@GoExtrovert Find VPs of Sales at US SaaS companies with 50 to 200 employees using HubSpot. Preview matches first.`
- `@GoExtrovert Show me pending LinkedIn comments waiting for approval without approving any.`

## Troubleshooting

If Gemini cannot see your workspace, start a fresh chat, mention `@GoExtrovert` explicitly, and verify browser OAuth completed on the right GoExtrovert account. Full reference: [GoExtrovert MCP Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp).
