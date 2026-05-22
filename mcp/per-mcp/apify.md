# Apify

Pre-built scrapers for specific platforms. Use when you need data from LinkedIn, Twitter, Google Maps, Amazon, Instagram, etc.

## When to use

- The data lives behind platform anti-scraping defenses (LinkedIn, Twitter)
- You need structured platform data (job posts, product listings, profiles)
- Someone's already built an Actor for the source you need

## When not to use

- The data is on a normal website — use Firecrawl
- You need search results — use Brightdata

## Setup

1. Sign up at [apify.com](https://apify.com). Free tier gets a small monthly credit.
2. Get an API token from Account → Integrations.
3. Paste into `.env` as `APIFY_TOKEN=apify_api_...`
4. Restart Claude Code.

## Test it

> "Search Apify for an actor that scrapes Twitter profiles."

## Common tools

| Tool | What it does |
|---|---|
| `search-actors` | Find Actors by topic |
| `fetch-actor-details` | Read an Actor's README and input schema |
| `call-actor` | Run an Actor with input parameters |
| `get-actor-run` | Check status of an async run |

## How to use it

```
1. search-actors("LinkedIn profile scraper") → list of candidate Actors
2. fetch-actor-details(actorId) → read input schema and pricing
3. call-actor(actorId, input) → run it
4. get the results
```

Don't skip step 2. Different Actors expect different input shapes, and pricing varies. Running one blind costs money.

## Cost

Each Actor sets its own price (per-result or per-minute). Free tier covers experimentation. Check pricing before running anything expensive.

## Gotcha

If a Actor returns unexpected output, it's almost always because the input shape didn't match. Re-read the Actor's README.
