# 03. CLI Tools

The handful of command-line tools that make Claude Code (and your own work) faster.

## Why these matter

When Claude Code searches files, it uses ripgrep under the hood. When you parse JSON output, you'll use jq. When you grab info from GitHub, you'll use the gh CLI. Having these installed makes everything else feel snappier.

## The toolbelt

### `rg` — ripgrep (fast grep)

```bash
brew install ripgrep    # macOS
sudo apt install ripgrep # Linux
```

Examples:

```bash
rg "TODO" .                  # find TODOs in current tree
rg "useState" --type ts      # only TypeScript files
rg -l "import React"         # list files (no content)
rg -A 3 "throw new Error"    # show 3 lines after each match
```

Skips `.gitignore`'d paths by default. 10-100x faster than `grep -r`.

### `fd` — fast find

```bash
brew install fd              # macOS
sudo apt install fd-find     # Linux (binary is `fdfind`)
```

```bash
fd "config" .                # find files matching pattern
fd -e md                     # only markdown files
fd -t d "test"               # only directories named test*
```

Faster and simpler than `find`. Respects `.gitignore`.

### `jq` — JSON parsing

```bash
brew install jq
```

```bash
cat data.json | jq '.users[]'                # iterate users
cat data.json | jq '.users[] | select(.active==true)'
gh pr list --json number,title | jq '.[] | .title'
```

Essential when you're chaining API calls and parsing responses.

### `gh` — GitHub CLI

```bash
brew install gh
gh auth login
```

```bash
gh pr list                                   # PRs in current repo
gh pr create --title "..." --body "..."      # create PR
gh issue view 123                            # read an issue
gh repo clone owner/name                     # clone
gh pr checks                                 # CI status of current PR
gh api repos/owner/name/commits              # raw API call
```

Faster than the GitHub web UI for any read or simple-create operation.

### `bat` — better cat (optional)

```bash
brew install bat
```

```bash
bat file.md           # syntax-highlighted view
bat -n file.py        # with line numbers
```

Nice for reading long outputs in your terminal. Not required.

## Patterns worth knowing

### Find files, then search them

```bash
fd -e md | xargs rg "TODO"
```

Find all markdown files, then ripgrep "TODO" in them.

### Pipe `gh` output through `jq`

```bash
gh pr list --json number,title,author --jq '.[] | [.number, .title, .author.login] | @tsv'
```

Get a clean tab-separated list of PRs.

### Quick API hits

```bash
curl -s https://api.github.com/repos/anthropics/claude-code/releases/latest | jq -r '.tag_name'
```

Latest release tag, in one line.

## Shell aliases worth setting

In your `~/.zshrc` or `~/.bashrc`:

```bash
alias gs='git status'
alias gd='git diff'
alias ll='ls -lah'
alias rg='rg --smart-case'   # case-insensitive unless query has uppercase
```

## When you don't have these

Claude Code falls back to slower tools (built-in find, plain grep) but you'll notice. Install the toolbelt once and never think about it again.

## Next

Read `setup/04-commands-basics.md` to learn the slash commands and modes you'll use daily.
