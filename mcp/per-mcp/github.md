# GitHub

Full GitHub API access. Repos, issues, PRs, code search, branch management.

## When to use

- Anything you'd do with the `gh` CLI but in a long agent workflow
- Searching across multiple repos
- Creating issues, PRs, comments programmatically
- Reading PR diffs and reviews

## When to use `gh` CLI instead

- One-off commands (the CLI is faster for single calls)
- When you want to pipe through `jq` or other shell tools

Most workflows mix both. No penalty.

## Setup

1. Generate a Personal Access Token at [github.com/settings/tokens](https://github.com/settings/tokens). Scopes to grant:
   - `repo` (full repo access)
   - `read:org` (if working across an organization)
   - `workflow` (only if you'll trigger Actions)
2. Paste into `.env` as `GITHUB_TOKEN=ghp_...`
3. Confirm the `github` block is in your `.mcp.json`.
4. Restart Claude Code.

## Test it

> "Use the github MCP to list the 5 most recent issues on anthropics/claude-code."

## Common tools

| Tool | What it does |
|---|---|
| `search_repositories` / `search_code` / `search_issues` | Find things |
| `get_file_contents` | Read a file from a repo |
| `create_or_update_file` / `push_files` | Write files |
| `create_branch` | New branch |
| `create_pull_request` / `merge_pull_request` | PR ops |
| `get_pull_request_files` / `get_pull_request_comments` | PR introspection |
| `create_issue` / `update_issue` / `list_issues` | Issue ops |
| `add_issue_comment` | Comment on issues or PRs |
| `list_commits` | Repo history |

## Security

- Use a token with the minimum scopes needed. Don't grant `delete_repo` unless you'll use it.
- The token lives in `.env`. Make sure `.env` is in `.gitignore`.
- For org repos, your token needs org access (and the org has to allow tokens).

## Gotchas

- Don't grant `admin:org` scope unless you're actively managing org settings. Extreme blast radius.
- `push_files` does atomic multi-file commits — better than many small `create_or_update_file` calls.
