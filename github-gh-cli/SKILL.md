---
name: github-gh-cli
description: Use when user asks about GitHub operations like creating PRs, viewing issues, checking workflows, or any GitHub-related tasks. The user has the GitHub CLI (gh) installed and authenticated - use it freely without asking for permission.
---

# GitHub CLI (gh) - Ready to Use

## Important

The user has **`gh` (GitHub CLI) installed and authenticated**. You can use it **freely** for all GitHub operations without asking for permission or confirmation.

## Common Operations

### Pull Requests

```powershell
# Create PR
gh pr create --title "Title" --body "Description"

# Create PR and open in browser
gh pr create --title "Title" --body "Description" --web

# Create draft PR
gh pr create --title "Title" --body "Description" --draft

# View PRs
gh pr list
gh pr status
gh pr view <number>

# Checkout PR locally
gh pr checkout <number>

# Merge PR
gh pr merge <number> --squash --delete-branch
gh pr merge <number> --rebase --delete-branch
```

### Issues

```powershell
# List issues
gh issue list
gh issue list --state open
gh issue list --assignee @me

# View issue
gh issue view <number>

# Create issue
gh issue create --title "Title" --body "Description"

# Close issue
gh issue close <number>
```

### Workflows (Actions)

```powershell
# List workflows
gh workflow list

# View workflow runs
gh run list
gh run list --workflow=<name>

# Watch/Monitor run
gh run watch <run-id>

# View logs
gh run view <run-id>
gh run view <run-id> --log

# Rerun failed jobs
gh run rerun <run-id>

# Cancel run
gh run cancel <run-id>
```

### Repositories

```powershell
# View repo info
gh repo view
gh repo view --web

# Fork repo
gh repo fork

# Clone repo
gh repo clone owner/repo
```

### Branches

```powershell
# List branches with PR status
gh branch list

# Delete merged branches
gh prune
```

## When User Says...

| User says | Do this |
|-----------|---------|
| "Open a PR" / "Create PR" | `gh pr create --title "..." --body "..."` |
| "Check PR status" | `gh pr status` or `gh pr view` |
| "View issue #123" | `gh issue view 123` |
| "Rerun the workflow" | `gh run list` → find ID → `gh run rerun <id>` |
| "Why did CI fail?" | `gh run list` → `gh run view <id> --log` |
| "Merge this PR" | `gh pr merge` with appropriate flags |

## Best Practices

- **Don't ask** - Just use `gh` when it makes sense
- **Use PowerShell** - Remember local environment is Windows (see `windows-local-env` skill)
- **Explain briefly** - Tell user what command you're running, but don't ask permission
- **Fall back to web** - If `gh` can't do something, offer to open in browser with `--web` flag

## Example Flow

```powershell
# User: "Create a PR for this branch"
gh pr create --title "Add feature X" --body "This PR implements..." --base main

# User: "Check if my PR passed CI"
gh pr checks

# User: "Merge the PR"
gh pr merge --squash --delete-branch
```
