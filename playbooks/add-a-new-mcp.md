# Add a New MCP

You want Claude Code to talk to a new service. About 15-30 minutes start to finish.

## Step 1: see if it already exists

Before building anything custom:

1. Search npm for `<service-name>-mcp` or `mcp-<service-name>`
2. Check the Anthropic MCP catalog in their docs
3. Search GitHub for `mcp <service-name>`
4. Check the Apify Store — many platforms have Actors

If a good MCP exists, install it. Don't reinvent.

## Step 2: get your keys

For most services:

1. Sign up / log in
2. Find the API tokens or OAuth settings (usually under Settings → API or Integrations)
3. Generate a token with **minimum required scopes**
4. Note any rate limits or quotas

For OAuth services (Gmail, Calendar, Drive): no key to generate. Auth happens on first MCP use.

## Step 3: add to .env

Open `.env` at your project root.

Add a line:

```bash
# YourService — what it's for
YOUR_SERVICE_API_KEY=xxx
```

Confirm `.env` is in `.gitignore`. You don't want to commit secrets.

## Step 4: add to .mcp.json

Open `.mcp.json`. Under `mcpServers`, add a block:

```json
"your-service": {
  "command": "npx",
  "args": ["-y", "actual-package-name"],
  "env": {
    "API_KEY": "${YOUR_SERVICE_API_KEY}"
  }
}
```

Get the exact package name from the MCP's README. Don't guess.

## Step 5: restart Claude Code

MCP connections are established at startup. Restart so the new MCP loads.

Then check: type `/mcp` in your session. The new server should show `connected`.

If it shows `error`:
- Verify the API key in `.env`
- Try running the server manually: `npx <package-name>` — see what stderr says
- Re-check the package name

## Step 6: smoke test

Try a basic operation:

> "Use the your-service MCP to [simplest operation]."

If it works, you're set.

If errors:
- Auth: check `.env`, verify scopes
- Wrong args: read the MCP's README for tool input shapes
- Tool not appearing: scope on the underlying service might be too narrow

## Step 7: add a per-MCP guide (optional but worth it)

If this is an MCP you'll come back to, write a short guide at `mcp/per-mcp/your-service.md` covering:
- When to use it (and when not to)
- Setup steps
- Common tools
- Gotchas you hit

Future-you will thank you.

## Common mistakes

- Hardcoding keys in `.mcp.json` instead of `.env`
- Granting over-scoped credentials (start minimal, expand if needed)
- Not restarting Claude Code after editing `.mcp.json`
- Skipping the smoke test, then hitting failures in real work later
- Installing MCPs "just in case" — tool surface bloat slows the model down

## When to skip MCP entirely

If you'll only call this service once or twice, just use `curl` in Bash. MCPs are infrastructure. Don't build infrastructure for one-offs.

Rule of thumb: if you'll use the service more than 3-5 times, install an MCP. Below that, `curl` is fine.
