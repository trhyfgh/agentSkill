---
name: obsidian-cli
description: Use when the user wants Codex to work with their local Obsidian vault through the Obsidian CLI, especially for project management, project logs, task tracking, knowledge capture, meeting notes, decisions, weekly reviews, vault maintenance, or automation commands. Prefer this skill when requests mention Obsidian CLI, obsidian command-line usage, project journals, project knowledge base workflows, or managing notes/tasks via the local Obsidian app.
metadata:
  short-description: Manage project notes with Obsidian CLI
---

# Obsidian CLI

Use this skill to operate the user's local Obsidian vault through `obsidian` commands and to design practical project-management workflows around notes, logs, tasks, decisions, and knowledge capture.

## First checks

1. Verify Obsidian is running or can be started by the CLI.
2. Run local CLI introspection before relying on memory:

```powershell
obsidian version
obsidian vaults verbose
obsidian help
```

3. If sandboxing blocks `obsidian`, rerun with approval. The command talks to the user's local Obsidian app.
4. Prefer explicit `vault="<vault name>"` in examples and automation once the vault name is known.

Known vault from this workspace's setup, if still valid:

```powershell
obsidian vault="森白树的知识库" ...
```

## Working style

- Do not read or alter the user's actual vault content unless the user asks for that specific operation.
- For destructive operations, avoid `delete permanent`, broad `overwrite`, and restore commands unless explicitly requested.
- Prefer `path=<folder/file.md>` for stable automation; use `file=<name>` only for interactive note lookup.
- When writing content with spaces or Chinese text, quote values. Use `\n` for multi-line note content.
- For project workflows, create repeatable commands and templates instead of one-off advice.

## Project management model

Recommend a structure like:

```text
Projects/
  Project-A/
    Project-A.md
    Logs/
    Meetings/
    Decisions/
    Knowledge/
    Tasks.md
    Archive/
Knowledge/
Daily/
Templates/
```

Use these conventions:

- Project entry page: goals, status, owner, risks, current focus, important links.
- Logs: dated project journal entries.
- Meetings: meeting notes with action items.
- Decisions: decision records with status and impact.
- Knowledge: reusable lessons, technical notes, and patterns discovered during the project.
- Tasks: Markdown tasks, preferably queryable by project folder or daily note.

Useful properties:

```text
status: active | paused | done | archived
type: project | log | meeting | decision | knowledge
project: [[Project-A]]
owner: name
reviewed: true | false
```

## Common workflows

For detailed command examples, read `references/obsidian-cli-project-workflows.md` only when needed.

### Create a project

1. Create `Projects/<Project>/<Project>.md`.
2. Set properties: `status=active`, `type=project`.
3. Create or link `Tasks.md`, `Logs/`, `Meetings/`, `Decisions/`, `Knowledge/`.
4. Add a bookmark for the project entry page if useful.

### Write a project log

Choose one:

- Append a project section to the daily note for lightweight logging.
- Create `Projects/<Project>/Logs/YYYY-MM-DD.md` for long-running projects.

Always include: progress, decisions, blockers, knowledge captured, next actions.

### Track tasks

Use:

```powershell
obsidian vault="<vault>" tasks todo verbose
obsidian vault="<vault>" tasks path="Projects/<Project>" todo verbose
obsidian vault="<vault>" task ref="<path.md:line>" toggle
```

Use `format=json` when the user wants automation, reports, or downstream processing.

### Capture knowledge

When a log contains reusable learning, create a knowledge note under `Projects/<Project>/Knowledge/` or global `Knowledge/`. Link it back to the project and give it `type=knowledge`.

### Review and maintain

For weekly project review, combine:

```powershell
obsidian vault="<vault>" tasks path="Projects" todo verbose
obsidian vault="<vault>" search:context query="风险" path="Projects"
obsidian vault="<vault>" search:context query="决策" path="Projects"
obsidian vault="<vault>" search:context query="知识沉淀" path="Projects"
```

For vault maintenance:

```powershell
obsidian vault="<vault>" unresolved counts verbose
obsidian vault="<vault>" orphans total
obsidian vault="<vault>" deadends total
obsidian vault="<vault>" tags counts sort=count
```

## Output expectations

When helping the user, provide:

- Specific PowerShell commands they can run.
- A short explanation of what each command changes or reads.
- Markdown templates when creating logs, meetings, decisions, or knowledge notes.
- Warnings before commands that mutate or delete notes.

