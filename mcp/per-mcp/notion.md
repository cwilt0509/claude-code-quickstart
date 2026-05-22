# Notion

Read and write Notion pages, databases, blocks, comments.

## When to use

- Persisting agent outputs as Notion pages
- Querying a Notion database (CRM, project tracker, knowledge base)
- Adding comments back to pages

## Setup

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations) → **New integration**.
2. Name it (e.g., "Claude Code Workspace"). Select your workspace.
3. Set capabilities: `Read content`, `Update content`, `Insert content` at minimum.
4. Copy the **Internal Integration Secret** (starts with `secret_`).
5. Paste into `.env` as `NOTION_API_KEY=secret_...`
6. **Share each page or database** with the integration:
   - Open the page → top right "..." → Connections → Add your integration
   - Pages inherit access from their parents, so sharing top-level pages covers their children.
7. Confirm the `notion` block is in your `.mcp.json`.
8. Restart Claude Code.

## Test it

> "Use the notion MCP to search for pages with 'meeting' in the title."

## Common tools

| Tool | What it does |
|---|---|
| `API-post-search` | Search pages and databases |
| `API-retrieve-a-page` / `API-retrieve-a-database` | Read |
| `API-query-data-source` | Query a database with filters |
| `API-post-page` | Create a new page |
| `API-patch-page` | Update properties of an existing page |
| `API-get-block-children` / `API-patch-block-children` | Read/write page content |
| `API-create-a-comment` | Add comments to pages |

## Schema gotcha

Notion's API has separate concepts for **pages**, **databases**, **data sources**, and **blocks**. A page in a database has typed properties. A page outside a database has only content. Spend 10 minutes reading [developers.notion.com](https://developers.notion.com) once — it saves hours later.

## Security

- The integration only sees pages you've explicitly shared with it.
- The token has full workspace integration permissions — treat it like any API secret.

## Gotchas

- Share only what you need. Don't share your entire workspace with one integration.
- If you're saving structured data, use database properties — not just text blocks. Properties are queryable.
