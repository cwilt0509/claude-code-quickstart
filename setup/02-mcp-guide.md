# 02. MCP Guide

MCP (Model Context Protocol) is how Claude Code talks to external services. Slack, Notion, GitHub, web scrapers, your email — they all connect through MCPs.

## How it works

```
Claude Code  <--stdio-->  MCP Server  <--HTTP-->  External Service
```

Each MCP server exposes tools that look like functions to Claude. The model picks one, fills in arguments, the server executes against the underlying service.

You configure which MCPs to load in `.mcp.json` at your project root.

## Why MCP over `curl`

You could have Claude call APIs directly with `curl` in Bash. Many people do for one-offs. MCP is better because:

- Tool schemas are loaded automatically, so the model knows what's available
- Keys live in `.env`, never seen by the model
- Errors are normalized into a shape the model can handle
- Pagination and streaming are built in

For one-off API calls, `curl` is fine. For anything you'll do twice, use an MCP.

## Setting up your first MCP

The kit's `mcp/.mcp.json.template` has examples for common services. Workflow:

1. Copy `mcp/.mcp.json.template` to `.mcp.json` at your project root
2. Copy `mcp/.env.example` to `.env`
3. Pick one MCP to start with (Firecrawl is a good first one)
4. Open the relevant per-MCP guide in `mcp/per-mcp/<name>.md`
5. Get your API key, paste it into `.env`
6. Delete the MCP blocks in `.mcp.json` you won't use right now
7. Restart Claude Code (or run `/mcp` to reconnect)

## Verifying an MCP works

In Claude Code, type `/mcp`. You'll see each configured server with `connected` or `error` status.

If something shows `error`:
- Check that the API key is set in `.env`
- Run the server manually: `npx <package-name>` — see what stderr says
- Restart Claude Code

## Common MCPs and what they're for

Web retrieval:
- **Firecrawl** — clean web scraping (use this first)
- **Playwright** — when Firecrawl can't render (JS-heavy sites, login flows)
- **Puppeteer** — fallback when Playwright fails
- **Brightdata** — SERP discovery, finding URLs to feed into Firecrawl
- **Apify** — platform-specific scrapers (LinkedIn, Twitter, Maps)

Source control:
- **GitHub** — repos, issues, PRs, code search

Communication:
- **Slack** — channels, messages, threads, reactions
- **Gmail** — email (OAuth, opens browser to authenticate)
- **Calendar** — events, scheduling (OAuth)

Knowledge / docs:
- **Notion** — pages, databases, blocks
- **Google Drive** — files, search (OAuth)

Each one has a per-MCP guide in `mcp/per-mcp/<name>.md` with the auth steps and gotchas.

## When to use which web tool

A simple rule of thumb:

1. **Static HTML page?** Firecrawl.
2. **JS-rendered SPA, or needs login/clicks?** Playwright.
3. **Playwright failed on a specific page?** Try Puppeteer.
4. **Need to discover URLs from a search?** Brightdata.
5. **Need platform-specific data (LinkedIn, Twitter)?** Apify.

Don't start at Playwright when Firecrawl would work — browser MCPs are 10-50x slower.

## Cost notes

| MCP | Cost |
|---|---|
| Playwright, Puppeteer | Free (local) — cost is time |
| GitHub, Slack, Notion, Gmail, Calendar, Drive | Free (you pay for the service itself) |
| Firecrawl | Cents per 100 pages |
| Apify | Varies wildly by Actor — check before running |
| Brightdata | Premium pricing, use surgically |

## Anti-patterns

- Loading every MCP "just in case." Each one adds tools the model has to consider. Load only what you'll use.
- Hardcoding secrets in `.mcp.json`. Use `${VAR}` and put values in `.env`.
- Treating MCP output as trusted without verification.
- Not restarting Claude Code after changing `.mcp.json`.

## Next

Pick an MCP from `mcp/per-mcp/`, follow its setup guide, and you'll have your first external service wired up.
