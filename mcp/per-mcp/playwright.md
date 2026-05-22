# Playwright

Browser automation. Use when Firecrawl can't handle the page — JS-heavy single-page apps, login flows, multi-step interactions.

## When to use

- The page is a JS-rendered app and view-source shows mostly nothing
- You need to fill forms, click buttons, follow multi-step flows
- The site needs you to be logged in
- You want a screenshot of the final rendered page

## When not to use

- The page is mostly static HTML — use Firecrawl. Browser automation is much slower.
- You just need search results — use Brightdata.

## Setup

Playwright runs locally. No API key.

1. Confirm the `playwright` block is in your `.mcp.json`.
2. Restart Claude Code.
3. First time it runs, Playwright downloads Chromium (~150 MB). After that it's instant.

## Test it

> "Use playwright to navigate to https://example.com and take a screenshot."

You should get back a screenshot.

## Common tools

| Tool | What it does |
|---|---|
| `browser_navigate` | Go to a URL |
| `browser_snapshot` | Get a structured view of the current page |
| `browser_take_screenshot` | Visual screenshot |
| `browser_click` / `browser_type` / `browser_fill_form` | Interact with the page |
| `browser_evaluate` | Run JavaScript in the page |
| `browser_wait_for` | Wait for content to appear |

## Pattern: log in then scrape

```
1. browser_navigate to the login page
2. browser_fill_form with credentials
3. browser_click submit
4. browser_wait_for the logged-in indicator
5. browser_navigate to the target page
6. browser_snapshot to get content
```

## Gotchas

- Playwright is slow (1-3 seconds per action). Don't use it for bulk work that Firecrawl could do.
- Don't `browser_evaluate(code)` with untrusted code — it's a code-execution surface.
- Remember to close the browser when done (`browser_close`) if you're in a long workflow.
