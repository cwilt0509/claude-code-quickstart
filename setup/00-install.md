# 00. Install Claude Code

About 10 minutes. Get Claude Code and a few useful tools on your machine.

## 1. Install Claude Code

### macOS

```bash
brew install anthropic/claude/claude
```

Or:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Linux

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows

Use WSL2 with the Linux instructions, or:

```powershell
iwr https://claude.ai/install.ps1 -useb | iex
```

### Verify

```bash
claude --version
```

You should see a version number. If not, restart your terminal and try again.

## 2. Sign in

```bash
claude login
```

Opens a browser. Sign in with your Anthropic account.

## 3. Install the IDE extension (recommended)

| IDE | Source |
|---|---|
| VS Code / Cursor / Windsurf | Marketplace, search "Claude Code" |
| JetBrains (IntelliJ, PyCharm, WebStorm) | Marketplace, search "Claude Code" |

Makes file links clickable, gives Claude visibility into what you have selected, integrates with terminal sessions.

## 4. Install the toolbelt

Claude Code uses these tools internally. Having them installed makes everything faster.

### macOS

```bash
brew install ripgrep fd jq gh bat
```

### Linux (Debian/Ubuntu)

```bash
sudo apt install ripgrep fd-find jq bat
```

Then install GitHub CLI separately from [cli.github.com](https://cli.github.com).

### What each does

| Tool | Why it matters |
|---|---|
| `rg` (ripgrep) | Fast searching across files |
| `fd` | Fast finding files by name |
| `jq` | Parses JSON output cleanly |
| `gh` | GitHub from the command line |
| `bat` | Better `cat` with syntax highlighting (optional but nice) |

### GitHub CLI sign-in

```bash
gh auth login
```

Walk through the prompts. Pick HTTPS, your scopes, cache credentials.

## 5. Open a workspace

```bash
cd /path/to/your-workspace
claude
```

On first launch, Claude Code reads `.claude/CLAUDE.md` and `.mcp.json` if they're there.

## 6. Smoke test

In Claude Code, type:

> "What's in this directory?"

You should get back a list of files and folders. If yes, Claude Code is working.

## Next

Read `setup/01-claude-code-basics.md` to understand how Claude Code actually works.
