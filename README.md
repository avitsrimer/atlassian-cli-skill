# atlassian-cli skill

Claude Code skill for interacting with Jira (and Confluence) via [`acli`](https://developer.atlassian.com/cloud/acli/).

## Install

```bash
# From the skill root
ln -s "$(pwd)" ~/.claude/skills/atlassian-cli
```

## Prerequisites

- `acli` installed: https://developer.atlassian.com/cloud/acli/guides/how-to-get-started/
- Authenticated: `acli jira auth login --web`

## What it does

- **Auto-enriches** Jira links and ticket keys dropped in conversation
- **Read operations** run directly: view, search (JQL), sprint, board, project
- **Write operations** (create, edit, transition, comment, etc.) always shown to user for confirmation before running

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill instructions + all read operations |
| `REFERENCE.md` | All write/CRUD operations with exact flags |
| `README.md` | This file |
