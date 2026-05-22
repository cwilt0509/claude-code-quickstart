# Brightdata

Search engine results and URL discovery. Use upstream of Firecrawl to find URLs you don't already have.

## When to use

- You need search results from Google or Bing at scale
- You're discovering URLs to feed into Firecrawl
- You need bulk SERP queries

## When not to use

- You already have URLs and just need to read them (use Firecrawl)
- You just need one quick web search (use built-in WebSearch)

## Setup

1. Sign up at [brightdata.com](https://brightdata.com). This is a commercial-grade service with minimums.
2. Get an API token from the dashboard.
3. Paste into `.env` as `BRIGHTDATA_API_KEY=`
4. Restart Claude Code.

## Test it

> "Use brightdata to search for 'best AI agent frameworks 2026' and return the top 5 results."

## Common tools

| Tool | What it does |
|---|---|
| `search_engine` | Google/Bing-style search returning structured results |
| `search_engine_batch` | Multiple search queries at once |
| `discover` | Find URLs matching a pattern |
| `scrape_as_markdown` | Single-page scrape (Firecrawl is better for this) |

## Cost

Brightdata is the most expensive MCP in this set. Use it surgically:
- Good: discovery sweeps to find 50 candidate URLs
- Good: bulk SERP queries (batch tool)
- Bad: single web searches (use WebSearch instead)
- Bad: scraping pages where you already have the URL (use Firecrawl)

## Typical pipeline

```
1. brightdata.search_engine → 50 candidate URLs
2. Filter to the most relevant 10
3. firecrawl.firecrawl_scrape on those 10
4. Synthesize what you found
```
