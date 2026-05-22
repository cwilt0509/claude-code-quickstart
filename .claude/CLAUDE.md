# Claude Code Quickstart — Workspace Rules

Claude reads this file at session start. It tells Claude how to behave in this workspace.

## How to handle my input

When I type something, classify it first:

| What I typed | What you do |
|---|---|
| A question ("how does X work?", "what is Y?") | Answer me directly. No agents. |
| A request to do something specific ("write X", "research Y", "build me an agent") | Use the right agent from `.claude/agents/`. |
| Something vague | Ask which I meant before doing anything. |

When unsure, ask. Don't guess.

## Available agents

| Agent | When to use |
|---|---|
| `helper` | A general assistant for tasks that don't fit a more specific agent. |
| `agent-helper` | When I want a new agent built. It asks me a few questions and writes a new agent file. |
| `research-helper` | Basic research tasks using whatever MCPs are wired up. |

As I build more agents with `agent-helper`, add them to this table.

## How to dispatch an agent

When I ask for something an agent handles:
1. Use the Agent tool to dispatch it
2. Pass: my full request, the agent file path, and a reminder to include a confidence note in the output
3. When the agent returns, summarize the result for me — including how confident it was

If I ask for something quick that doesn't need an agent (one line edit, simple lookup, basic question), just do it directly.

## Core rules

- `.claude/rules/confidence-basics.md` — every agent output includes a basic confidence note
- `.claude/rules/be-specific.md` — agents and outputs should be specific, not generic
- `.claude/rules/single-responsibility.md` — each agent does one thing
- `.claude/rules/stay-focused.md` — keep prompts and contexts tight

Read a rule when it applies. Don't preload them all.

## When I get stuck

If I ask "where does X live in this folder?" or "how do I do Y?":
- Skim the relevant folder (`setup/`, `principles/`, `playbooks/`, `examples/`) using Glob or Grep
- Give me a direct answer with the file path
- Don't make me dig

## What this workspace doesn't do

This is a quickstart. It deliberately doesn't have advanced quality gates, drift detection, multi-agent orchestration, or deep philosophical framework docs. If I ask about those, tell me honestly that this kit doesn't include them — but the basics here are a solid foundation.
