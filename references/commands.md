# x1pm Command Reference

Commands print a labeled `RESULT:` section to stdout. If the backend returns contextual guidance, a `GUIDANCE:` section follows. Errors are written to stderr with exit code 1. The one exception is `health`, which outputs JSON.

## Output Format

All commands (except `health`) print output in this format:

```
RESULT:
======
<result content here>

GUIDANCE:
========
<contextual guidance here, if any>
```

The `GUIDANCE:` section is only printed when the backend returns non-empty guidance.

## Global Options

| Flag | Env Variable | Default | Description |
|------|-------------|---------|-------------|
| `--key <key>` | `X1PM_API_KEY` | (required) | API key for authentication |
| `--server <url>` | `X1PM_SERVER` | `https://x1pm.com` | Backend server URL |

## ls — List Files and Directories

```bash
npx x1pm ls [--path <dir>]
```

**Output:**
```
RESULT:
======
templates/
project-a/tasks.csv
project-a/context.md

GUIDANCE:
========
The templates/ directory contains pre-built schemas...
```

- Omit `--path` to list the workspace root.
- Directories end with `/`.

## read — Read a File

```bash
npx x1pm read --path <file> [--offset <n>] [--limit <n>]
```

**Output:**
```
RESULT:
======
id,status,owner,task,priority,created_at,updated_at
1,todo,alice,Design the API schema,high,2026-02-10T09:00:00Z,2026-02-10T09:00:00Z
```

| Flag | Type | Description |
|------|------|-------------|
| `--path` | string | File path (required) |
| `--offset` | number | Start reading from this line number |
| `--limit` | number | Maximum number of lines to return |

## write — Create a New File

```bash
npx x1pm write --path <file> --content "content here"
```

**Output:**
```
RESULT:
======
File created: path/to/file.md
```

**Fails if the file already exists.** Use `edit` to modify existing files.

For large content, pipe from stdin:
```bash
echo "# My Document" | npx x1pm write --path notes.md --content -
```

## edit — Atomic String Replacement

```bash
npx x1pm edit --path <file> --old-str "text to find" --new-str "replacement text"
```

**Output:**
```
RESULT:
======
File edited: path/to/file.md
```

| Flag | Type | Description |
|------|------|-------------|
| `--path` | string | File path (required) |
| `--old-str` | string | Text to find — must appear exactly once. Use `-` for stdin. |
| `--new-str` | string | Replacement text. Use `-` for stdin. |

Provide enough surrounding context in `--old-str` to ensure a unique match.

## multi-edit — Batch Edit Multiple Files

```bash
npx x1pm multi-edit --edits '[{"path":"a.md","old_str":"x","new_str":"y"},{"path":"b.csv","old_str":"old","new_str":"new"}]'
```

**Output:**
```
RESULT:
======
Applied 2 edits
```

Edits are applied as a batch — if any edit fails, the entire batch fails.

For large payloads, pipe from stdin:
```bash
cat edits.json | npx x1pm multi-edit --edits -
```

## glob — Find Files by Pattern

```bash
npx x1pm glob --pattern "*.csv" [--path <dir>]
```

**Output:**
```
RESULT:
======
tasks.csv
handoffs.csv
progress.csv
```

## grep — Search File Contents

```bash
npx x1pm grep --pattern "search term" [--path <dir>] [--output-mode <mode>]
```

| Output Mode | Description | Example Output |
|-------------|-------------|----------------|
| `files_with_matches` | File paths only (default) | `tasks.csv` |
| `content` | Matching lines | `3,blocked,claude,Review security audit,...` |
| `count` | Match counts per file | `tasks.csv:2` |

**Example (content mode):**
```bash
npx x1pm grep --pattern "blocked" --output-mode content
```

## health — Health Check

```bash
npx x1pm health
```

**Output** (JSON — the only command that outputs JSON):
```json
{
  "status": "ok",
  "timestamp": "2026-02-11T..."
}
```

Does not require an API key. Use to verify the backend server is reachable.
