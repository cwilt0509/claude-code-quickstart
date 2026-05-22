# 05. Verify

Quick smoke test. Confirms everything's wired before you start building.

## 1. Claude Code is installed

```bash
claude --version
```

You should see a version number. If not, redo `00-install.md`.

## 2. CLI tools are installed

```bash
rg --version && fd --version && jq --version && gh --version
```

All four should print versions.

## 3. Claude Code reads CLAUDE.md

Open Claude Code in your workspace:

```bash
cd /path/to/workspace
claude
```

Then ask:

> "What rules am I operating under in this workspace?"

You should see Claude reference content from `.claude/CLAUDE.md` and `.claude/rules/`. If it says "I don't have access," verify `.claude/CLAUDE.md` exists in your workspace root.

## 4. Built-in tools work

> "List the markdown files in the current directory."

Should return a file list.

> "Find references to 'agent' in the rules folder."

Should return matches.

## 5. MCPs are connected (if you've set them up)

Type `/mcp` in your session.

Each configured server should show `connected`. If any show `error`:
- Check that the relevant API key is in `.env`
- Run the server manually: `npx <package-name>` (the package name is in `.mcp.json`)
- Restart Claude Code

## 6. Starter agents work

> "Dispatch the helper agent. Summarize what's in this folder in 3 sentences."

You should get back a summary plus a confidence note at the end.

If it doesn't dispatch, check `.claude/agents/helper.md` exists.

## 7. agent-helper can build a new agent

> "Dispatch agent-helper. I want an agent that drafts short Twitter/X posts about [topic you care about]."

It should ask you a few questions, then write a new agent file to `.claude/agents/`.

After it runs, check that:
- The file actually got created
- The CLAUDE.md agent table got updated (if not, you can update it manually)

## All passing?

You're ready. Open `NEXT-STEPS.md` for what to try next.

## If something's broken

Most issues fall into a few buckets:

| Problem | Try |
|---|---|
| "Command not found" | Re-run `00-install.md` |
| MCP not connecting | Check `.env` keys, restart Claude Code |
| Agent not dispatching | Verify the file exists in `.claude/agents/` |
| Permission prompts everywhere | Adjust the allowlist in `.claude/settings.json` |
| Session feels slow | Run `/compact` or `/clear` to reset context |

For anything stubborn, ask Claude directly in your session: "Help me debug why my [thing] isn't working. Walk through possible causes." Claude is good at debugging its own setup.
