# Puppeteer

Backup browser automation. Use when Playwright fails on a specific site.

## When to use

- Playwright is erroring out on a page and you've already retried
- A specific site's detection bypasses Puppeteer but not Playwright (rare)

## When not to use

- As your default — start with Playwright. Better-maintained, richer toolset.
- For static pages — use Firecrawl.

## Setup

No API key. Runs locally.

1. Confirm the `puppeteer` block is in your `.mcp.json`.
2. Restart Claude Code.

## Common tools

| Tool | What it does |
|---|---|
| `puppeteer_navigate` | Go to URL |
| `puppeteer_screenshot` | Visual capture |
| `puppeteer_click` / `puppeteer_fill` | Interact |
| `puppeteer_evaluate` | Run JavaScript |

Pretty much the same capabilities as Playwright with an older API.

## Why ship both

You don't have to. If you find Playwright always works for you, you can remove Puppeteer from your `.mcp.json` to reduce the tool surface. The kit includes both as a fallback chain because some users' workflows hit edges where one works better than the other.
