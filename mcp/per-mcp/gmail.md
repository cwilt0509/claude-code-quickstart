# Gmail

Read, draft, label, search Gmail. OAuth, so the first run opens a browser to authenticate.

## When to use

- Drafting outreach emails for you to review and send
- Searching threads for context ("what did we agree with X?")
- Labeling and organizing
- Reading replies

## Be careful

Email has high blast radius. **Don't let an agent send email autonomously** until you've heavily tested. Default pattern: agents draft, you review, you send.

## Setup

OAuth. No env var needed.

1. Confirm the `gmail` block is in your `.mcp.json`.
2. Restart Claude Code.
3. First time you use a Gmail tool, a browser opens for OAuth. Grant minimum scopes.
4. After that, tokens are cached locally.

## Test it

> "Use gmail to search for unread threads in the last 7 days."

## Common tools

| Tool | What it does |
|---|---|
| `search_threads` | Find threads (uses Gmail's search syntax: `from:`, `is:unread`, etc.) |
| `get_thread` | Read a full thread |
| `create_draft` | Draft an email (does NOT send) |
| `list_drafts` | See pending drafts |
| `list_labels` / `create_label` / `update_label` / `delete_label` | Label management |
| `label_message` / `label_thread` / `unlabel_message` / `unlabel_thread` | Apply labels |

## Default to drafts, not sends

This kit's default is drafts only. The pattern:

```
1. Agent uses create_draft to draft an email
2. You review in Gmail UI
3. You hit send manually
```

This keeps a human in the loop for everything outbound. If you want autonomous sending later, opt in deliberately.

## Gotchas

- Search with specific filters (`from:`, `subject:`, dates). Unbounded queries return noise.
- Don't create dozens of labels per run — clutters your inbox.
- OAuth tokens are stored locally. Treat your machine accordingly.
