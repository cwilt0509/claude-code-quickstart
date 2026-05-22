# Claude Code Quickstart

A simple, friendly starter kit for anyone getting into Claude Code and building their first agents. Drop it into a workspace, follow START-HERE, and you'll have a working setup in about an hour.

This isn't a full agentic framework. It's a clean on-ramp. Once you're comfortable with the basics, you can go as deep as you want from here.

## What's inside

```
claude-code-quickstart/
├── README.md            ← you are here
├── START-HERE.md        ← the 60-minute path from zero to running
├── NEXT-STEPS.md        ← what to try once you're set up
│
├── .claude/             ← Claude Code reads this folder on session start
│   ├── CLAUDE.md        ← tells Claude how you want it to behave
│   ├── settings.json.template
│   ├── agents/          ← 3 starter agents you can use immediately
│   └── rules/           ← 4 basic rules every output follows
│
├── setup/               ← install Claude Code + tools, wire up MCPs
├── mcp/                 ← MCP templates + per-service setup guides
├── principles/          ← 6 short docs on how to think about agents
├── playbooks/           ← 4 recipes for common things
└── examples/            ← 4 example agent files to learn from or copy
```

## Who this is for

People new to Claude Code who want a starter kit that actually works, isn't overwhelming, and gets you to your first dispatched agent without making you read a manual.

If you've been using Claude Code for a while and want a more comprehensive operating framework, this kit can be your foundation. Build on top of it however you want.

## The fast path

1. Read `START-HERE.md` (5 min)
2. Walk through `setup/00-install.md` (10 min)
3. Set up MCPs you'll use (`setup/02-mcp-guide.md` and the relevant per-MCP guides) (15 min)
4. Read `setup/01-claude-code-basics.md` (15 min)
5. Open Claude Code in this folder and try the prompts in `NEXT-STEPS.md` (10 min)

About an hour from zero to running. Then iterate.

## What you'll be able to do

By the end:
- Claude Code installed and configured
- A few MCPs wired up (Slack, Notion, GitHub, web scraping, etc.)
- 3 starter agents in `.claude/agents/` you can dispatch
- Understand how to write new agents yourself
- Know how to add new MCPs as you need them

What you build from there is up to you.
