# Google Calendar

Read, create, update events. Check availability. OAuth, like Gmail.

## When to use

- Reading your schedule to surface upcoming events
- Finding free time for meeting proposals
- Creating events from drafted invites
- Updating attendees or details on existing events

## Setup

OAuth. No env var.

1. Confirm `calendar` block is in `.mcp.json`.
2. Restart Claude Code.
3. First use opens a browser. Grant the requested scopes.

## Test it

> "Use calendar to list my events this week."

## Common tools

| Tool | What it does |
|---|---|
| `authenticate` | Triggers OAuth flow (first run) |
| `complete_authentication` | Completes the OAuth handshake |
| (Plus standard event CRUD: list, get, insert, update, delete events; freebusy queries) |

## Common patterns

### Today's schedule

> "Use calendar to list my events today and summarize them."

### Find a meeting slot

> "Use calendar's freebusy query on [emails]. Find a 30-min gap in business hours next week."

### Create from a draft

> "Use calendar to create an event: title [X], time [Y], attendees [Z]."

(Confirm with the user before actually creating.)

## Gotchas

- Don't create events without user confirmation. Calendar is shared state — bad events spam colleagues.
- Don't query unbounded date ranges. Always cap.
- Grant read-only scope if you don't need to create events. Lower blast radius.
