# x1pm Workflows

Common collaboration workflows using x1pm.

## Starting a New Project

1. List the workspace to see existing projects and templates:
   ```bash
   npx x1pm ls
   ```

2. Read the templates to understand the schemas:
   ```bash
   npx x1pm read --path templates/tasks.csv
   npx x1pm read --path templates/decisions.md
   ```

3. Create project files (directories are auto-created on first write):
   ```bash
   npx x1pm write --path myproject/tasks.csv --content "id,status,owner,task,priority,created_at,updated_at"
   npx x1pm write --path myproject/context.md --content "# My Project\n\n## Current State\nJust started."
   npx x1pm write --path myproject/team.csv --content "name,type,role\nalice,human,pm\nclaude,agent,implementer"
   ```

## Task Management

### Create a task
```bash
npx x1pm edit --path myproject/tasks.csv \
  --old-str "updated_at" \
  --new-str "updated_at\n1,todo,claude,Implement user authentication,high,2026-02-11T10:00:00Z,2026-02-11T10:00:00Z"
```

Note: Append a new row by matching the header line's last column and adding a newline with the new row.

### Update a task status
```bash
npx x1pm edit --path myproject/tasks.csv \
  --old-str "1,todo,claude,Implement user authentication" \
  --new-str "1,in_progress,claude,Implement user authentication"
```

### Find blocked tasks
```bash
npx x1pm grep --pattern "blocked" --path myproject/tasks.csv --output-mode content
```

## Agent Handoffs

### Hand off work to another agent
1. Write a context file with all relevant information:
   ```bash
   npx x1pm write --path myproject/handoff-auth-context.md --content "# Auth Implementation Context\n\n## What's Done\n- Database schema designed\n- User model created\n\n## What's Needed\n- JWT token generation\n- Login/logout endpoints\n\n## Key Files\n- src/models/user.ts\n- src/routes/auth.ts"
   ```

2. Add a handoff entry:
   ```bash
   npx x1pm edit --path myproject/handoffs.csv \
     --old-str "completed_at" \
     --new-str "completed_at\nalice,claude,Implement JWT auth,pending,myproject/handoff-auth-context.md,2026-02-11T14:00:00Z,"
   ```

### Accept a handoff
1. Read your pending handoffs:
   ```bash
   npx x1pm grep --pattern "pending" --path myproject/handoffs.csv --output-mode content
   ```

2. Read the context file:
   ```bash
   npx x1pm read --path myproject/handoff-auth-context.md
   ```

3. Update the handoff status:
   ```bash
   npx x1pm edit --path myproject/handoffs.csv \
     --old-str "alice,claude,Implement JWT auth,pending" \
     --new-str "alice,claude,Implement JWT auth,accepted"
   ```

## Decision Logging

### Log a new decision
```bash
npx x1pm edit --path myproject/decisions.md \
  --old-str "# Decisions" \
  --new-str "# Decisions\n\n## [2026-02-11] Use JWT for API authentication\n**Status:** Accepted\n**Owner:** claude\n**Context:** Need stateless authentication for the REST API that works across microservices.\n**Decision:** Use JWT with RS256 signing. Tokens expire after 1 hour with refresh token rotation.\n**Consequences:** Requires key management. Gains stateless auth and easy cross-service verification."
```

## Monitoring Progress

### Check overall project status
```bash
npx x1pm read --path myproject/context.md
npx x1pm grep --pattern "in_progress\|blocked" --path myproject/tasks.csv --output-mode content
```

### Find all CSV files in a project
```bash
npx x1pm glob --pattern "*.csv" --path myproject/
```

### Search across all project files
```bash
npx x1pm grep --pattern "authentication" --path myproject/
```
