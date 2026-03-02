---
name: atlassian-cli
description: Fetches and displays Jira work item details, searches issues via JQL, and views sprint/board/project info using acli. Auto-triggers when a Jira ticket key (e.g. PROJ-123) or Atlassian URL is mentioned with intent to learn more. For creating, editing, transitioning, commenting, or any other write operation, reads REFERENCE.md first.
allowed-tools: Bash, Read, AskUserQuestion
---

# Atlassian CLI

Interact with Jira (and optionally Confluence) via `acli`. Read operations run directly. Any write operation requires explicit user confirmation — see [REFERENCE.md](REFERENCE.md).

## Auto-trigger conditions

Activate this skill when the user:
- Pastes or mentions a Jira URL: `https://*.atlassian.net/browse/PROJ-123`
- References a bare ticket key like `PROJ-123` with clear intent to know more (e.g. "what's the status of PROJ-123", "look at PROJ-123", "tell me about PROJ-123")
- Explicitly invokes `/atlassian-cli`

Do NOT trigger on bare ticket keys used as identifiers without intent to fetch (e.g. "I just fixed PROJ-123" in passing).

## Healthcheck

Before any operation, verify auth:
```bash
acli jira auth status
```

If not authenticated, tell the user to run:
```bash
acli jira auth login --web
```

## Read operations

### View a work item
```bash
acli jira workitem view KEY-123
acli jira workitem view KEY-123 --json --fields '*all'
acli jira workitem view KEY-123 --fields 'summary,status,assignee,description,comment,parent,labels,priority'
```

Default fields: `key, issuetype, summary, status, assignee, description`

When auto-enriching from a dropped link or key: fetch with `--fields 'summary,status,assignee,description,parent,labels,priority'` and present a clean summary. Do not dump raw JSON at the user.

### Search with JQL
```bash
acli jira workitem search --jql "assignee = currentUser() AND status != Done ORDER BY updated DESC"
acli jira workitem search --jql "project = PROJ AND sprint in openSprints()" --fields "key,summary,status,assignee"
acli jira workitem search --jql "..." --limit 20 --json
acli jira workitem search --jql "..." --paginate   # fetch all results
```

### View sprint
```bash
acli jira sprint view --id <sprint-id> --json
acli jira sprint list-workitems --sprint <sprint-id> --board <board-id>
acli jira sprint list-workitems --sprint <sprint-id> --board <board-id> --fields "key,summary,assignee,status"
```

### List sprints on a board
```bash
acli jira board list-sprints --id <board-id> --state active
acli jira board list-sprints --id <board-id> --state active,future --json
```

### Find boards
```bash
acli jira board search
acli jira board get --id <board-id>
```

### List projects
```bash
acli jira project list --recent
acli jira project list --paginate --json
```

### View project
```bash
acli jira project view <PROJECT-KEY>
```

### List comments
```bash
acli jira workitem comment list --key KEY-123
```

### List attachments
```bash
acli jira workitem attachment list --key KEY-123
```

### List linked issues
```bash
acli jira workitem link list --key KEY-123
```

## Confluence (basic, may be unstable)

```bash
acli confluence auth status
acli confluence space list
acli confluence space view <SPACE-KEY>
```

If any Confluence command fails, note that `acli` Confluence support is unstable and inform the user.

## Write operations

For **any** operation that modifies data — create, edit, transition, comment, assign, delete, clone — read [REFERENCE.md](REFERENCE.md) for the correct command, then **show the exact command to the user and ask for confirmation before running it**.

Never run a write operation silently.
