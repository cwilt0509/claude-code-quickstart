# Google Drive

List, search, read files in Google Drive. OAuth.

## When to use

- Reading Google Docs, Sheets, or Slides that aren't in your local workspace
- Searching across a shared drive
- Pulling source documents into an agent's context (a brief, a transcript)

## When not to use

- For files in your project filesystem (read those directly)
- For large file collections (Drive search has limits — sync down what you need)

## Setup

OAuth. No env var.

1. Confirm `drive` block is in `.mcp.json`.
2. Restart Claude Code.
3. First use opens browser for OAuth. `drive.readonly` is usually enough.

## Test it

> "Use drive to search for files containing 'Q1 plan'."

## Common tools

| Tool | What it does |
|---|---|
| `authenticate` / `complete_authentication` | OAuth handshake |
| (Plus standard tools: list files, search, get file content, export Docs to markdown) |

## Read a Doc as markdown

Google Docs aren't markdown natively. The MCP can export them on request. Ask for markdown export when pulling a Doc into Claude.

## Gotchas

- Don't pull entire Drives into context. Search for what you need.
- Read-only scope is much lower blast radius than write. Default to read-only.
- Drive is a source. Pull into your local workspace; don't keep querying Drive every time.
