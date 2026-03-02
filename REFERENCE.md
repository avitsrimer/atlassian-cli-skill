# Atlassian CLI — Write Operations Reference

All operations in this file modify Jira data. **Always show the exact command to the user and ask for confirmation before running.**

---

## Work item — Create

```bash
acli jira workitem create \
  --summary "Task summary" \
  --project "PROJ" \
  --type "Task"

# With more fields
acli jira workitem create \
  --summary "Bug: login fails" \
  --project "PROJ" \
  --type "Bug" \
  --assignee "user@example.com" \
  --description "Steps to reproduce..." \
  --label "bug,regression" \
  --parent "PROJ-10"

# Self-assign
acli jira workitem create --summary "..." --project "PROJ" --type "Task" --assignee "@me"

# From JSON file
acli jira workitem create --from-json workitem.json

# Generate JSON template first
acli jira workitem create --generate-json
```

**Types:** Epic, Story, Task, Bug, Sub-task (project-dependent)

---

## Work item — Edit

```bash
# Edit summary
acli jira workitem edit --key KEY-123 --summary "New summary"

# Edit multiple fields
acli jira workitem edit --key KEY-123 \
  --summary "Updated" \
  --description "New description" \
  --assignee "user@example.com" \
  --labels "label1,label2"

# Edit multiple keys at once
acli jira workitem edit --key "KEY-1,KEY-2,KEY-3" --assignee "@me"

# Edit via JQL
acli jira workitem edit --jql "project = PROJ AND status = 'To Do'" --assignee "user@example.com" --yes

# Remove assignee
acli jira workitem edit --key KEY-123 --remove-assignee

# Remove labels
acli jira workitem edit --key KEY-123 --remove-labels "old-label"

# Skip confirmation prompt
acli jira workitem edit --key KEY-123 --summary "..." --yes
```

---

## Work item — Transition (status change)

```bash
# Transition single issue
acli jira workitem transition --key KEY-123 --status "In Progress"
acli jira workitem transition --key KEY-123 --status "Done"

# Transition multiple
acli jira workitem transition --key "KEY-1,KEY-2" --status "In Review"

# Transition via JQL
acli jira workitem transition --jql "project = PROJ AND assignee = currentUser()" --status "In Progress"

# Skip confirmation
acli jira workitem transition --key KEY-123 --status "Done" --yes
```

Common status names (project-dependent): `To Do`, `In Progress`, `In Review`, `Done`, `Blocked`

---

## Work item — Assign

```bash
acli jira workitem assign --key KEY-123 --assignee "user@example.com"
acli jira workitem assign --key KEY-123 --assignee "@me"
```

---

## Work item — Comment

```bash
# Add comment
acli jira workitem comment create --key KEY-123 --body "This is a comment"

# Comment via JQL
acli jira workitem comment create --jql "project = PROJ AND status = 'In Review'" --body "Please review"

# Edit last comment
acli jira workitem comment create --key KEY-123 --body "Updated comment" --edit-last

# Update specific comment
acli jira workitem comment update --key KEY-123 --comment-id <id> --body "Revised comment"

# Delete comment
acli jira workitem comment delete --key KEY-123 --comment-id <id>
```

---

## Work item — Clone

```bash
acli jira workitem clone --key KEY-123
```

---

## Work item — Delete

```bash
acli jira workitem delete --key KEY-123
```

**Destructive.** Confirm twice before running.

---

## Work item — Archive / Unarchive

```bash
acli jira workitem archive --key KEY-123
acli jira workitem unarchive --key KEY-123
```

---

## Work item — Link

```bash
# List link types first
acli jira workitem link type

# Create a link
acli jira workitem link create --key KEY-123 --link-type "blocks" --target KEY-456

# Delete a link
acli jira workitem link delete --key KEY-123 --link-id <id>
```

---

## Sprint — Create / Update / Delete

```bash
# Create sprint
acli jira sprint create --board <board-id> --name "Sprint 42" --start-date "2025-01-01" --end-date "2025-01-14"

# Update sprint
acli jira sprint update --id <sprint-id> --name "Sprint 42 revised"

# Delete sprint
acli jira sprint delete --id <sprint-id>
```

---

## Board — Create / Delete

```bash
acli jira board create --name "My Board" --type scrum --project "PROJ"
acli jira board delete --id <board-id>
```

---

## Project — Create / Update / Archive / Delete

```bash
acli jira project create --name "New Project" --key "NP" --type software
acli jira project update <PROJECT-KEY> --name "Renamed"
acli jira project archive <PROJECT-KEY>
acli jira project restore <PROJECT-KEY>
acli jira project delete <PROJECT-KEY>
```

**Delete is irreversible.** Always confirm explicitly.

---

## Confluence — Write (unstable)

```bash
acli confluence space create --name "My Space" --key "MS"
acli confluence space update <SPACE-KEY> --name "Renamed"
acli confluence space archive <SPACE-KEY>
acli confluence space restore <SPACE-KEY>
```

Note: `acli` Confluence support is unstable. If commands fail, inform the user and suggest using the Confluence web UI.

---

## Bulk create

```bash
acli jira workitem create-bulk --from-json issues.json
```

JSON format: array of issue objects, each with `summary`, `project`, `type`, and optional fields.

---

## Auth management

```bash
acli jira auth login --web
acli jira auth login --site "mysite.atlassian.net" --email "user@example.com" --token
acli jira auth logout
acli jira auth switch
```
