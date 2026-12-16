# GoExtrovert for Claude

Connect Claude to your [GoExtrovert](https://www.goextrovert.com/ai-agents/claude-linkedin-connector) account to run warm LinkedIn outreach in plain language. Find B2B prospects, track buying signals, review AI-drafted comments and DMs in your voice, and manage campaigns without leaving Claude.

This plugin connects to GoExtrovert's hosted remote MCP server (`https://mcp.goextrovert.com`) over Streamable HTTP with OAuth 2.0 sign-in. No local server installation or API key is required.

## Install

Install from the Claude Directory, or in Claude Code run:

```text
/plugin install goextrovert --marketplace GoExtrovert/linkedin-mcp-server
```

After installing, complete the browser OAuth sign-in when prompted by Claude.

## What you can do

- Search B2B buyers with Lead Finder and import selected prospects into campaigns.
- Review, edit, approve, or skip pending LinkedIn comment drafts and comment replies.
- Triage LinkedIn DM threads, draft replies in your saved voice, and manage follow-ups.
- Monitor buying signals, profile viewers, and campaign performance across workspaces.
- Manage campaigns, prospect lists, notes, voices, working hours, and daily limits.

## Data sources, legal basis, and opt-outs

- **Data sources:** Business contact and prospect data returned through GoExtrovert comes from the user's connected LinkedIn account, publicly available business profiles and posts, third-party B2B data providers, and prospect lists or notes supplied by the workspace user.
- **Legal basis:** GoExtrovert processes B2B contact data to perform contracts with business customers and under legitimate interests for B2B sales, prospecting, and relationship management (and consent where required by law).
- **Opt-out and removal:** Any listed person can request access, correction, opt-out, or deletion of their personal data at any time by emailing `privacy@goextrovert.com`.
- **Outreach opt-outs:** Claude sends LinkedIn comments or DMs only when explicitly directed by the user. Customers must comply with applicable outreach and privacy laws and honor recipient opt-out requests promptly. When a recipient asks to opt out or not be contacted, users must stop outreach immediately by skipping or canceling queued messages and removing the prospect from campaigns and lists in GoExtrovert (or recipients can request removal directly via `privacy@goextrovert.com`).

## Requirements

- A [GoExtrovert](https://www.goextrovert.com) account (10-day free trial available).

## Example prompts

- `Show me my active GoExtrovert campaigns and saved voices.`
- `Show me the comments waiting for approval across all my campaigns. Do not approve anything.`
- `Find VPs of Sales at US SaaS companies with 50 to 200 employees that use HubSpot. Preview matches first.`

## Links

- Documentation: https://www.goextrovert.com/ai-agents/claude-linkedin-connector
- Help Center: https://docs.goextrovert.com
- Privacy Policy: https://www.goextrovert.com/privacy
- Terms of Service: https://www.goextrovert.com/terms
