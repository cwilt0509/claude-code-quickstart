# 01. Claude Code Basics

About 15 minutes. The mental model + the moving parts.

## The mental model

Claude Code is two things glued together:

1. **A Claude model** that reads your input, reasons, and writes output.
2. **A harness** around it that handles tool calls, file reads/writes, MCP connections, and runs the CLAUDE.md you give it.

Most "Claude Code is doing X weird" questions come down to: is it the model or the harness? The harness is configured by your files. The model is configured by your prompt and what's loaded.

## What files Claude Code reads

When you open a session in a folder, Claude Code looks for:

| File | What it does |
|---|---|
| `.claude/CLAUDE.md` | Tells Claude how to behave in this workspace |
| `.claude/settings.json` | Settings: permissions, hooks, model default |
| `.claude/agents/*.md` | Agent definitions (each is a focused worker) |
| `.claude/rules/*.md` | Rules referenced from CLAUDE.md |
| `.claude/skills/*/SKILL.md` | Custom slash commands |
| `.mcp.json` | Which MCP servers to spin up |

Plus `~/.claude/CLAUDE.md` (your personal global preferences) and `~/.claude/settings.json`.

## CLAUDE.md is the most important file

It's the contract Claude reads on every session start. Keep it focused:
- Who Claude is in this workspace (operator, coder, assistant)
- How to handle different kinds of input
- Available agents and when to use each
- Rules to follow

Keep it under 100 lines. If it gets longer, push detail into rule or skill files.

## Useful slash commands

Type `/` in any session to see what's available. The ones you'll use most:

| Command | What it does |
|---|---|
| `/help` | Lists all commands |
| `/clear` | Clears conversation context (start fresh) |
| `/compact` | Compresses the conversation so far, then continues |
| `/model` | Switches model mid-session |
| `/cost` | Shows tokens and dollars used so far |
| `/mcp` | Manages MCP servers (status, reconnect, debug) |
| `/permissions` | Adjusts permissions for this session |
| `/init` | Generates a starter CLAUDE.md |
| `/review` | Code-reviews the current diff |
| `/memory` | Opens the memory directory |

## Plan Mode

Press `Shift+Tab` to toggle. In Plan Mode, Claude can read and analyze but cannot edit or write. You see what it's planning to do before it does it.

Use Plan Mode before any non-trivial change. Cheap insurance against the wrong implementation.

## Permissions

In `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Bash(rg:*)", "Read(*)"],
    "deny": ["Bash(rm -rf*)"]
  }
}
```

Allow lets specific tool calls run without asking. Deny blocks them. Default behavior (when nothing matches) is to prompt you.

Be specific. `Bash(*)` defeats the safety net.

## Hooks

Hooks are shell commands the harness runs on events. Useful for:
- Auto-formatting after edits
- Logging tool calls
- Running tests after changes

Example in `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          { "type": "command", "command": "npx prettier --write \"$CLAUDE_FILE_PATHS\"" }
        ]
      }
    ]
  }
}
```

Events: `PreToolUse`, `PostToolUse`, `Stop`, `Notification`.

Environment variables available in hooks: `$CLAUDE_TOOL_NAME`, `$CLAUDE_FILE_PATHS`, `$CLAUDE_USER_INPUT`.

## Tools Claude can call

Built in:

| Tool | What it does |
|---|---|
| `Read` | Read a file |
| `Write` | Write a file (overwrites) |
| `Edit` | Surgical edit to an existing file |
| `Bash` | Run shell commands |
| `Glob` | Find files by pattern |
| `Grep` | Search file contents |
| `Agent` | Spawn a sub-agent in isolated context |
| `WebFetch` | Fetch a single URL |
| `WebSearch` | Built-in web search |

Plus any MCP tools you've wired up.

## Sub-agents

The `Agent` tool spawns a sub-agent with its own context window. It reads your `.claude/agents/*.md` files. When you dispatch one, it gets fresh context, does its job, returns a single response.

Use sub-agents when:
- The task is non-trivial enough to want a focused worker
- You want measurable output (each agent's output has a confidence note)
- You want to keep your main session's context lean

## Context management

Claude has a finite context window. When sessions get long, the harness compresses older messages. You can also:

- `/clear` to start completely fresh
- `/compact` to compress the conversation so far and continue
- `/resume` to pick up a prior session

The 5-minute cache rule: if you wait more than 5 minutes between turns, you lose the prompt cache and the next turn re-reads from scratch (slower and more expensive). Stay active when working.

## Common mistakes

1. **Letting CLAUDE.md grow to 300 lines.** Tax compounds on every session.
2. **Granting `Bash(*)` to skip prompts.** Defeats safety. Allow specific patterns.
3. **Not using Plan Mode for big changes.** You'll redo work.
4. **Treating MCP outputs as trusted.** External data can be wrong or malicious. Verify.

## Next

Read `setup/02-mcp-guide.md` to understand how Claude Code talks to external services.
