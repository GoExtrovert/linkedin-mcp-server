# Connect GoExtrovert to Grok Bot

Connect Grok Bot to your LinkedIn outreach workspace through the [GoExtrovert Grok Bot LinkedIn integration](https://www.goextrovert.com/ai-agents/grok-bot-linkedin). GoExtrovert runs your campaigns, comment pacing, and DM queue from an isolated cloud session while you steer them from Grok Bot.

- **Server URL:** `https://mcp.goextrovert.com`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (browser sign-in, no API key)

## Requirements

Grok Bot custom MCP servers require Premium, Super, or Ultra on The X Subscription (or an eligible linked Cursor, SuperGrok, X Premium+, or Grok Business plan).

## Setup steps

1. Open a Grok Bot chat and send:

```text
Add this MCP server: https://mcp.goextrovert.com
```

2. Confirm that the server URL matches `https://mcp.goextrovert.com`.
3. Open the sign-in link Grok Bot returns, complete OAuth sign-in to GoExtrovert in the browser, and click **Allow**.
4. Return to Grok Bot, type `@`, and select GoExtrovert (listed as `Extrovert` if using the default connector name).

## Verify the connection

Start a new chat, mention the connector with `@`, and send:

```text
Check my GoExtrovert connection. Look at my account, tell me what is ready or waiting for me, and suggest the next step.
```

## Example prompts

- `Show me my active GoExtrovert campaigns and saved voices.`
- `Find founders at US SaaS companies with 1 to 10 employees. Show a preview only; do not import.`
- `Show me the LinkedIn comments waiting for approval across all my campaigns. Do not approve anything.`
- `Draft a short reply to the latest DM conversation in my saved voice without sending it.`

## Troubleshooting

If Grok Bot says it cannot see your GoExtrovert tools, start a fresh chat, invoke the connector explicitly with `@`, and verify that browser OAuth completed on the intended GoExtrovert account.

For other MCP clients or team-selection options, see the [GoExtrovert MCP Help Center](https://docs.goextrovert.com/en/articles/15465125-connect-goextrovert-to-an-ai-assistant-mcp).
