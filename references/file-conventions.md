# x1pm File Conventions

x1pm supports only Markdown (`.md`) and CSV (`.csv`) files. The workspace includes pre-built coordination templates in the `templates/` directory. Use these schemas when creating new project files.

## tasks.csv

Task tracking for the team.

**Columns:** `id, status, owner, task, priority, created_at, updated_at`

| Column | Type | Values |
|--------|------|--------|
| `id` | number | Auto-incrementing integer |
| `status` | enum | `todo`, `in_progress`, `blocked`, `done` |
| `owner` | string | Agent name or person's name |
| `task` | string | Description of the work item |
| `priority` | enum | `low`, `medium`, `high` |
| `created_at` | ISO 8601 | Timestamp when created |
| `updated_at` | ISO 8601 | Timestamp of last update |

**Example:**
```csv
id,status,owner,task,priority,created_at,updated_at
1,in_progress,alice,Design the API schema,high,2026-02-10T09:00:00Z,2026-02-11T14:30:00Z
2,todo,bob,Write integration tests,medium,2026-02-10T09:00:00Z,2026-02-10T09:00:00Z
3,blocked,claude,Review security audit,high,2026-02-11T10:00:00Z,2026-02-11T16:00:00Z
```

## decisions.md

Structured decision log. Append new entries — do not overwrite old ones.

**Format:**
```markdown
## [YYYY-MM-DD] Decision Title
**Status:** Proposed | Accepted | Deprecated
**Owner:** (name)
**Context:** (why this decision is needed)
**Decision:** (what was decided)
**Consequences:** (impact and trade-offs)
```

**Example:**
```markdown
## [2026-02-10] Use PostgreSQL for primary datastore
**Status:** Accepted
**Owner:** alice
**Context:** Need a reliable RDBMS that supports JSON columns for flexible schemas.
**Decision:** Use PostgreSQL 16 with JSONB columns for metadata fields.
**Consequences:** Team needs PostgreSQL experience. Gains strong query performance and ecosystem support.
```

## handoffs.csv

Agent-to-agent or person-to-person work handoffs with full context.

**Columns:** `from_name, to_name, task, status, context_file, created_at, completed_at`

| Column | Type | Values |
|--------|------|--------|
| `from_name` | string | Who is handing off |
| `to_name` | string | Who receives the handoff |
| `task` | string | Description of the work |
| `status` | enum | `pending`, `accepted`, `completed`, `rejected` |
| `context_file` | string | Path to a `.md` file with detailed context |
| `created_at` | ISO 8601 | When the handoff was created |
| `completed_at` | ISO 8601 | When the handoff was completed (empty if pending) |

**Example:**
```csv
from_name,to_name,task,status,context_file,created_at,completed_at
alice,bob,Review API design,pending,project/api-review-context.md,2026-02-11T10:00:00Z,
bob,claude,Implement auth middleware,completed,project/auth-context.md,2026-02-10T14:00:00Z,2026-02-11T09:00:00Z
```

## context.md

Free-form Markdown summarizing the current project state. Keep this updated as the source of truth for anyone joining the project.

**Recommended sections:**
```markdown
# Project Context

## Current State
(What's happening right now)

## Key Decisions
(Link to or summarize recent decisions)

## Active Tasks
(What's in progress)

## Blockers
(What's stuck and why)

## Next Steps
(What should happen next)
```

## progress.csv

Milestone and completion tracking.

**Columns:** `contributor, task_id, milestone, status, notes, timestamp`

| Column | Type | Description |
|--------|------|-------------|
| `contributor` | string | Who did the work |
| `task_id` | number | References `id` in tasks.csv |
| `milestone` | string | Name of the milestone |
| `status` | string | Free-form status description |
| `notes` | string | Additional context |
| `timestamp` | ISO 8601 | When this was logged |

## team.csv

Team member roster.

**Columns:** `name, type, role`

| Column | Type | Values |
|--------|------|--------|
| `name` | string | Display name |
| `type` | enum | `human`, `agent` |
| `role` | string | Function (e.g., researcher, implementer, reviewer, pm) |
