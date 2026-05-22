# Start Here

You just opened the Claude Code Quickstart. Here's the 60-minute path from "I have this folder" to "I'm using Claude Code with my own agents."

Read this top to bottom before you start clicking around.

## What this kit gives you

A working baseline:
- A `.claude/` folder Claude Code reads on session start, with 3 useful starter agents
- A blank MCP template you fill with your own API keys to connect to Slack, Notion, GitHub, web scrapers, and more
- Step by step setup docs that get you from a fresh laptop to a wired-up workspace
- Example agent files to learn from when you want to write your own
- A few principles and playbooks so you don't have to discover everything the hard way

## Step 1: copy this folder into a workspace

If this folder will be your workspace, you're already set. Skip to Step 2.

If you want to use it as a template for a different project folder, copy the `.claude/` and `mcp/` folders into that project:

```bash
cp -r .claude /path/to/your-workspace/
cp -r mcp /path/to/your-workspace/
```

You can leave the rest (`setup/`, `principles/`, `playbooks/`, `examples/`) wherever you want for reference.

## Step 2: install Claude Code

Open `setup/00-install.md` and follow it end to end. Takes about 10 minutes.

You'll install Claude Code, sign in, and add a few useful command line tools (ripgrep, jq, gh).

## Step 3: read the basics

Open `setup/01-claude-code-basics.md`. About 15 minutes of reading. Covers how Claude Code actually works: how it reads your CLAUDE.md, what slash commands are, how to use MCPs, and what hooks do.

You don't have to memorize it. Skim and bookmark.

## Step 4: wire up your first MCP

MCPs are how Claude Code talks to external services. Slack, Notion, GitHub, web scrapers, your email — they all connect through MCPs.

1. Open `mcp/.mcp.json.template` and `mcp/.env.example`
2. Copy them to `.mcp.json` and `.env` at your project root
3. Pick one MCP to start with. Firecrawl is a good first one because it lets Claude scrape any web page.
4. Open `mcp/per-mcp/firecrawl.md` and follow the setup steps
5. Get your API key, paste it into `.env`, restart Claude Code
6. Test it: ask Claude to scrape a URL

About 15 minutes. After this you'll understand the pattern and adding more MCPs is fast.

## Step 5: try the starter agents

Open Claude Code in your workspace:

```bash
cd /path/to/your-workspace
claude
```

You have three starter agents:

- `helper` — a general assistant for any task that doesn't fit another agent
- `agent-helper` — helps you write new agent files by asking a few questions and producing the file
- `research-helper` — does basic research using your wired-up MCPs

Try this:

> "Dispatch agent-helper. I want to build an agent that drafts short LinkedIn posts about [topic you care about]."

It'll ask you a few questions and produce a new agent file in `.claude/agents/`. That new agent is now part of your system. You can dispatch it any time.

## Step 6: pick your direction

Open `NEXT-STEPS.md`. It has a list of specific things to try based on what you do for work or for fun.

## When you get stuck

Three good options:

1. **Ask Claude directly.** Claude Code reads this whole folder, so you can ask "where in this folder is X explained?" and it'll find it.
2. **Read the relevant principle or playbook.** `principles/` has 6 short docs on how to think about agents. `playbooks/` has 4 recipes for common things.
3. **Check the example agents.** `examples/` has 4 fully written agent files you can read and copy.

## What this kit doesn't include

To keep things simple, this kit deliberately leaves out:
- Advanced quality gates, drift detection, predictive risk assessment
- Multi-agent orchestration patterns
- The deep philosophy of context economics, dispatch thresholds, etc.

Those are real tools but they're not what you need on day one. Day one is "get something working." This kit is for day one through month two.

When you outgrow it, you'll know. The patterns you learn here transfer cleanly.

## Ready

Open `setup/00-install.md` and let's go.
