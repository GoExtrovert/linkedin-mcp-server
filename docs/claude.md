# Connect GoExtrovert to Claude (Desktop, Web, and Claude Code)

Connect Claude to your LinkedIn workflow through the [GoExtrovert Claude LinkedIn connector](https://www.goextrovert.com/ai-agents/claude-linkedin-connector). GoExtrovert runs your campaigns, comment pacing, and DM queue in the cloud while you manage them from Claude.

- **Server URL:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (browser sign-in, no API key)

## Claude Web and Claude Desktop

Works on any Claude plan (free plans allow one custom connector).

1. Open **Customize -> Connectors** in Claude, click **+ Add**, and select **Add custom connector**.
2. Enter `GoExtrovert` as the name and `https://mcp.goextrovert.com` as the server URL. Keep the detected options and click **Add**.
3. Click **Connect** next to GoExtrovert, complete OAuth sign-in in the browser, and click **Allow**.
4. Start a new chat, click **+ -> Connectors**, and enable GoExtrovert.

On Claude Team or Enterprise plans, an organization Owner adds `https://mcp.goextrovert.com` once under **Organization settings -> Connectors -> Add -> Custom -> Web**. Members then click **Connect** under **Customize -> Connectors**.

## Claude Code

Run this command in your terminal outside Claude Code:

```bash
claude mcp add --transport http --scope user goextrovert https://mcp.goextrovert.com
```

Then start `claude`, run `/mcp`, select `goextrovert`, and choose **Authenticate** to sign in via your browser.

## Verify the connection

Start a new chat and ask:

```text
Check my GoExtrovert connection. Look at my account, tell me what is ready or waiting for me, and suggest the next step.
```

## Example prompts

- `Show me my active GoExtrovert campaigns and saved voices.`
- `Show me the comments waiting for approval across all my campaigns. Do not approve anything.`
- `Find VPs of Sales at US SaaS companies with 50 to 200 employees that use HubSpot. Preview matches first.`

## Troubleshooting

If Claude says it cannot see your GoExtrovert tools, verify the connector is toggled on in the current chat, confirm you clicked **Allow** during browser OAuth, and open a fresh conversation. Full reference: [GoExtrovert MCP Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp).
