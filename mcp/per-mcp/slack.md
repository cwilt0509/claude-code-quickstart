# Slack

Send messages, read channels, post threads, add reactions.

## When to use

- Sending agent-generated digests to a channel
- Reading channel history for signals
- Posting updates to threads (e.g., long-running task progress)

## Setup (the longest of any MCP)

1. Go to [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → "From scratch."
2. Name it (e.g., "Claude Code Bot"). Pick the workspace.
3. Under **OAuth & Permissions**, add bot token scopes:
   - `chat:write` — send messages
   - `channels:history` — read public channel messages
   - `channels:read` — list channels
   - `users:read` — resolve user IDs
   - `reactions:write` — add reactions
   - `groups:history` + `groups:read` if you want private channels
4. Click **Install to Workspace** at the top of the OAuth page.
5. Copy the **Bot User OAuth Token** (starts with `xoxb-`) into `.env` as `SLACK_BOT_TOKEN=`
6. Find your **Team ID**: open Slack in browser, the URL contains `/T01ABCDE2/...` — `T01ABCDE2` is your team ID.
7. Paste into `.env` as `SLACK_TEAM_ID=T...`
8. **Invite the bot to each channel** you want it to read or post to (`/invite @your-bot-name`).
9. Restart Claude Code.

## Test it

> "Use the slack MCP to list channels in my workspace."

## Common tools

| Tool | What it does |
|---|---|
| `slack_post_message` | Post to a channel |
| `slack_reply_to_thread` | Reply in a thread |
| `slack_get_channel_history` | Read recent messages |
| `slack_get_thread_replies` | Read a thread's replies |
| `slack_add_reaction` | Add an emoji reaction |
| `slack_list_channels` | List channels |
| `slack_get_users` / `slack_get_user_profile` | Resolve users |

## Security

- Bot tokens are powerful. Only grant the scopes you need.
- The bot can only see channels it's invited to.
- Don't post agent output to public channels without review until the workflow is well-tested.

## Gotchas

- Slack rate-limits aggressively. Don't loop tight calls.
- Bot tokens look like `xoxb-...`. User tokens (`xoxp-...`) are different and most MCPs want the bot one.
