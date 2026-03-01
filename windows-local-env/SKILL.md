---
name: windows-local-env
description: Use when running Shell commands on the user's local machine. The user runs Windows locally with PowerShell, but has Linux on remote servers/containers. Always use PowerShell syntax for local commands, not bash.
---

# Windows Local Environment

## Critical Rule

When using the Shell tool to run commands on the user's **local machine**, use **PowerShell syntax**, NOT bash syntax.

## Environment Context

- **Local OS**: Windows (PowerShell)
- **Remote OS**: Linux (containers, servers, CI/CD)

## PowerShell Quick Reference

| Bash | PowerShell |
|------|------------|
| `cd path` | `cd path` or `Set-Location path` |
| `ls` | `ls` or `Get-ChildItem` |
| `cat file` | `cat file` or `Get-Content file` |
| `pwd` | `pwd` or `Get-Location` |
| `&&` | `;` (semicolon) |
| `\` (line continuation) | `` ` `` (backtick) |
| `$VAR` | `$env:VAR` |
| `export VAR=value` | `$env:VAR = "value"` |
| `rm -rf dir` | `Remove-Item -Recurse -Force dir` |
| `mkdir -p dir` | `mkdir dir` or `New-Item -ItemType Directory -Force dir` |
| `cp src dest` | `Copy-Item src dest` |
| `mv src dest` | `Move-Item src dest` |
| `touch file` | `New-Item -ItemType File file` |
| `grep pattern file` | `Select-String pattern file` |
| `find . -name "*.ext"` | `Get-ChildItem -Recurse -Filter "*.ext"` |

## Conditional Execution

```powershell
# Instead of: command1 && command2
command1; if ($?) { command2 }

# Instead of: command1 || command2  
command1; if (-not $?) { command2 }
```

## Examples

```powershell
# Chain commands
cd S:\Documents\Code\project; npm install

# Check if previous succeeded
git checkout main; if ($?) { git pull }

# Use environment variables
echo $env:PATH

# Copy/Move files
Copy-Item src\file.txt dest\file.txt
Move-Item old.txt new.txt
```

## When to Use Bash Instead

Use bash syntax ONLY when:
- Running commands inside Docker containers (`docker exec ...`)
- Running commands on remote Linux servers (SSH)
- Writing scripts specifically for Linux environments
- CI/CD pipelines that explicitly use Linux runners
