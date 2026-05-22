# 04. Commands Basics

The slash commands, modes, and keyboard shortcuts you'll use every day.

## Slash commands

Type `/` in any session to see the list. The ones you'll use most:

### Session management

| Command | What it does |
|---|---|
| `/clear` | Wipes the conversation, starts fresh |
| `/compact` | Compresses the conversation into a structured summary, then continues |
| `/resume` | Resumes a prior session (combined with `claude --resume` from CLI) |
| `/cost` | Shows tokens and dollars used so far |

### Configuration

| Command | What it does |
|---|---|
| `/config` | Opens the settings UI |
| `/model` | Switches model mid-session (e.g., `/model sonnet`) |
| `/permissions` | Adjusts permissions for this session |
| `/mcp` | Lists MCP servers, lets you reconnect, debug |

### Information

| Command | What it does |
|---|---|
| `/help` | Lists all commands |
| `/release-notes` | Shows what changed in your version |
| `/memory` | Opens the memory directory |

### Code-specific

| Command | What it does |
|---|---|
| `/init` | Generates a starter CLAUDE.md for the current repo |
| `/review` | Code-reviews the current diff |
| `/security-review` | Security audit of pending changes |

## Plan Mode

Press `Shift+Tab` to toggle.

In Plan Mode:
- Claude can read and analyze freely
- Claude CANNOT edit, write, or run commands that change anything
- You see what Claude is planning before any changes happen

Use it before any non-trivial task. Write something like "plan how you'd implement X" and Claude produces a plan. Approve it (the system has a way to exit Plan Mode and execute) or redirect.

Cheap insurance against the wrong implementation.

## Fast Mode

If you're on Opus, you can toggle Fast Mode with `/fast`. Same model, faster streaming. Good for iterative work where you want Opus reasoning at near-Sonnet speed.

Sonnet and Haiku don't have Fast Mode — they're already faster.

## Keyboard shortcuts

| Action | Default |
|---|---|
| Submit | `Enter` |
| New line in prompt | `Shift+Enter` |
| Toggle Plan Mode | `Shift+Tab` |
| Cancel current operation | `Ctrl+C` (twice to exit) |
| Resume last session | `claude --resume` from CLI |

## Custom slash commands

Drop a file at `.claude/skills/<name>/SKILL.md` and it becomes `/<name>`. Useful for recurring multi-step things you do often.

This kit doesn't ship any custom commands, but you can build them as you go. The basic shape:

```markdown
---
name: my-command
description: One-liner about what it does and when to use it.
---

# My Command

## When to use
[trigger conditions]

## What I do
[the steps]
```

Type the trigger phrase or `/my-command` to invoke.

## Power-user habits

1. **Use `/compact` aggressively.** Don't wait for the session to choke. Compress when work is done and you're moving to a new topic.
2. **Use Plan Mode before big changes.** Even if you're confident, the plan often reveals something you didn't think of.
3. **Run `/cost` periodically.** Helps you notice if a session is getting expensive without you noticing.
4. **Use `--resume` if you're returning to work.** Picks up where you left off.

## Next

Read `setup/05-verify.md` to make sure everything's wired up.
