# When Something Breaks

When something stops working, here's how to find the problem without spinning your wheels.

## Step 1: figure out what kind of break it is

Common categories:

| Symptom | Likely cause |
|---|---|
| "Command not found" | Tool not installed (re-run `setup/00-install.md`) |
| MCP shows `error` in `/mcp` | Auth, package name, or service issue |
| Agent gives wrong output every time | Prompt issue |
| Agent gives wrong output sometimes | Input variance or weak prompt |
| Session feels slow | Context bloat (too much loaded) |
| Permission prompts on everything | Allowlist too restrictive |
| Strange tool behavior | Maybe a stale MCP — restart Claude Code |

## Step 2: confirm the symptom

Reproduce it. Don't fix something based on a vague memory.

- For agent issues: run it on the same input that failed, see if it fails the same way
- For tool issues: run the exact failing command again
- For session issues: notice when it happens — at session start? Mid-session?

## Step 3: change one thing, test

The cardinal rule: change ONE thing, then test. If you change five things at once, you can't tell what fixed it.

Examples:

| Problem | Try |
|---|---|
| MCP not connecting | Check the API key in `.env`. Restart. |
| MCP still not connecting | Run `npx <package>` manually, read stderr |
| Agent bad output | Read the prompt, find the most likely missing instruction, add it, test |
| Permission prompts | Add the specific tool call to your allowlist in settings.json |
| Slow session | Run `/compact` or `/clear` |

## Step 4: read the relevant doc if stuck

The kit has docs for most things:

- `setup/02-mcp-guide.md` for MCP issues
- `mcp/per-mcp/<name>.md` for specific MCP issues
- `principles/05-basic-failure-handling.md` for general failure thinking
- `setup/01-claude-code-basics.md` for how the harness works

## Step 5: ask Claude to help debug

If you're stuck, just ask:

> "MCP X keeps showing 'error' in /mcp status. Walk me through possible causes."

> "My agent Y produces output that's too long every time. What's likely wrong in the prompt?"

Claude is good at debugging its own setup. Lay out the symptom clearly, let it suggest causes.

## Common failures and fixes

### "Claude Code can't read my CLAUDE.md"

- Verify the file exists at `.claude/CLAUDE.md` (not at the root)
- Restart Claude Code
- Check file permissions

### "MCP package not found"

- The package name in `.mcp.json` is wrong
- Check the MCP's README for the actual package name on npm
- Some packages have changed names — check the current docs

### "Agent keeps producing first-draft quality output"

- The prompt doesn't have a clear "what good looks like" section
- Add example outputs or anti-patterns
- Specify length, tone, structure explicitly

### "Confidence scores are all 0.9"

- The agent is inflating. Add to the prompt: "Score honestly. Default to medium unless you have triangulated sources."

### "Session is slow before I've done anything"

- Too much in the active layer
- CLAUDE.md too long (aim for <100 lines)
- Too many MCPs loaded (disable ones you don't need this session via `/mcp`)

## The three-strike rule

If something fails 3 times in a row, **stop**. Don't try a 4th time. Investigate the cause. Otherwise you waste hours.

## When it's truly stuck

If you've tried everything reasonable and it still won't work:

- Delete the broken thing (agent file, MCP entry, hook config) and start over
- Try a different approach (use `curl` instead of the MCP, use direct work instead of an agent)
- Take a break and come back — sometimes 15 minutes away surfaces the answer

There's no shame in starting over. It's often faster than debugging.
