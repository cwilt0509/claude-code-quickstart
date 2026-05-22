# Firecrawl

Web scraping. Your first-choice tool for grabbing content from any website. Fast, cheap, easy.

## When to use

- Reading a single web page cleanly
- Crawling all pages on a site
- Searching the web and getting back actual content (not just URLs)

## When not to use

- Pages that need login or interaction (use Playwright)
- Just doing a quick "what's at this URL" — use the built-in WebFetch

## Setup

1. Sign up at [firecrawl.dev](https://firecrawl.dev). Free tier has plenty for getting started.
2. Copy your API key from the dashboard.
3. Paste it into `.env` as `FIRECRAWL_API_KEY=fc-...`
4. Confirm the `firecrawl` block is in your `.mcp.json` (it's in the template).
5. Restart Claude Code.

## Test it

In Claude Code:

> "Use firecrawl to scrape https://example.com and tell me what's on the page."

If you get back the page content, you're set.

## What it can do

| Tool | What it does |
|---|---|
| `firecrawl_scrape` | Grab one page as clean markdown |
| `firecrawl_crawl` | Crawl multiple pages on a site |
| `firecrawl_map` | List all URLs on a site |
| `firecrawl_search` | Web search returning content |
| `firecrawl_extract` | Pull structured data from a page |

## Cost

A few cents per 100 pages. Free tier covers basic use. Set a `limit` on crawls — accidentally crawling a 10,000 page site costs money.

## Gotcha

If a site is JS-heavy and Firecrawl returns mostly empty content, switch to Playwright. Most sites work fine in Firecrawl though.
