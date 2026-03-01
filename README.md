# Agent Skills

Personal [Kimi Code CLI](https://github.com/moonshot-ai/Kimi) skills for my development environment.

## Skills

### `windows-local-env`

Reminds Kimi to use PowerShell syntax when running local commands (Windows locally, Linux remotely).

**Key points:**
- Use `;` instead of `&&` for command chaining
- Use `if ($?)` for conditional execution
- PowerShell equivalents for common bash commands

### `github-gh-cli`

Allows Kimi to freely use the GitHub CLI (`gh`) for PRs, issues, workflows without asking permission.

**Covers:**
- PR creation, viewing, merging
- Issue management
- Workflow/Actions monitoring
- Repository operations

## Installation

```bash
# Copy skills to Kimi's skills directory
cp -r windows-local-env github-gh-cli ~/.config/agents/skills/
```

Or on Windows (PowerShell):
```powershell
Copy-Item -Recurse windows-local-env, github-gh-cli $env:USERPROFILE\.config\agents\skills\
```

## Structure

Each skill follows the [Kimi Skill format](https://docs.kimi.dev/building/skills):

```
skill-name/
└── SKILL.md          # Skill definition with YAML frontmatter
```

## License

MIT
