# PARA Diary Share Obsidian Workflow

This is a generic Obsidian workflow skill for helping ai agent（Claude,codex,etc） initialize and manage an Obsidian vault organized as `PARA + Diary + Share`.

It does not bind to any personal vault name, local path, project name, or language preference, so it can be reused across different Obsidian vaults.

## What This Skill Covers

This skill helps with:

- Initializing an Obsidian vault folder structure
- Deciding where notes belong using the PARA method
- Managing project notes, project logs, project tasks, and decision records
- Distilling project experience into long-term Area or Resources notes
- Copying polished knowledge into Share as audience-ready material
- Recording daily or weekly logs in Diary
- Archiving diary files older than one month into year subfolders
- Using Obsidian CLI for task queries, search, create, append, move, and maintenance operations

Recommended structure:

```text
000-Sketch/
100-Projects/
200-Area/
300-Resources/
400-Archives/
900 - Diary/
Share/
```

## Folder Meanings

`000-Sketch`  
For temporary ideas, rough notes, inbox material, and content that is not ready to classify.

`100-Projects`  
For active work with a clear goal, deadline, deliverable, or finish point.

`200-Area`  
For ongoing responsibilities, skills, roles, domains, and long-lived areas of attention.

`300-Resources`  
For reusable reference material that is not tied to a specific project or ongoing responsibility.

`400-Archives`  
For completed, paused, abandoned, or inactive material that is still worth keeping.

`900 - Diary`  
For daily or weekly logs. By default, the latest month stays in the diary root, and older diary files are archived into year subfolders.

`Share`  
For polished notes prepared for other people. This is a sharing-copy area, not the canonical home of knowledge.

## How To Trigger

In Codex, explicitly mention this skill:

```text
Use $obsidian-para-workflow to initialize an Obsidian knowledge base.
```

You can also describe the task naturally:

```text
Help me organize this Obsidian vault with PARA + Diary + Share.
```

```text
Create a project folder with a project entry page and task page.
```

```text
Help me write today's diary entry.
```

```text
Help me decide whether this note belongs in Projects, Area, or Resources.
```

```text
Turn this note into a Share-ready version.
```

## Prerequisites

Make sure Obsidian CLI is installed and enabled locally.

Common checks:

```powershell
obsidian version
obsidian vaults verbose
obsidian help
```

If there are multiple vaults, specify the target vault:

```powershell
obsidian vault="<vault>" ...
```

Replace `<vault>` with the actual Obsidian vault name.

## Initializing The Structure

The skill recommends creating `_index.md` files to initialize folders. This creates the folder and also gives each folder a useful index note inside Obsidian.

Example:

```powershell
obsidian vault="<vault>" create path="000-Sketch/_index.md" content="# Sketch\n\nRaw capture and unclear ideas.\n"
obsidian vault="<vault>" create path="100-Projects/_index.md" content="# Projects\n\nActive outcomes and deliverables.\n"
obsidian vault="<vault>" create path="200-Area/_index.md" content="# Area\n\nOngoing responsibilities and domains.\n"
obsidian vault="<vault>" create path="300-Resources/_index.md" content="# Resources\n\nReusable references.\n"
obsidian vault="<vault>" create path="400-Archives/_index.md" content="# Archives\n\nInactive or completed material.\n"
obsidian vault="<vault>" create path="900 - Diary/_index.md" content="# Diary\n\nDaily and weekly logs.\n"
obsidian vault="<vault>" create path="Share/_index.md" content="# Share\n\nPolished copies for sharing.\n"
```

## Diary Rules

Default rules:

- Keep the latest month's diary files in `900 - Diary/`
- Move diary files older than one month into `900 - Diary/<year>/`
- Use weekly files by default, such as `2026-06-Week-2.md`
- Append each day's content as a dated section inside the weekly file
- Use separate daily files only if the user explicitly asks for them

Diary template:

```markdown
## YYYY-MM-DD

### Progress

- 

### Project Log

- 

### Learned

- 

### Next

- [ ] 
```

## Project Rules

Each project should usually use this structure:

```text
100-Projects/<project>/
  <project>.md
  Logs/
  Decisions/
  Knowledge/
  Tasks.md
```

The project entry page should track:

- Project goal
- Current focus
- Risks
- Decisions
- Knowledge to distill
- Next tasks

## Knowledge Distillation Flow

This skill recommends the following knowledge flow:

```text
Diary -> Project -> Area / Resources -> Share
```

Meaning:

- `Diary` records what happened today
- `Project` records project context and project progress
- `Area / Resources` preserve reusable knowledge
- `Share` stores a polished copy suitable for other people

## Sharing Rules

The `Share` folder should only contain polished copies that are ready to share.

When preparing a share note, the skill follows these rules:

- Identify where the source note lives
- Keep the source note in its PARA folder
- Create a sharing copy at `Share/<title>.md`
- Remove details that are not appropriate for the target audience
- Avoid overwriting an existing share note unless explicitly requested

## Common Requests

```text
Use $obsidian-para-workflow to initialize my vault.
```

```text
Use $obsidian-para-workflow to create a project named Payment Refactor.
```

```text
Use $obsidian-para-workflow to help me write today's diary.
```

```text
Use $obsidian-para-workflow to turn this project experience into a Resources note.
```

```text
Use $obsidian-para-workflow to turn this note into a Share-ready version.
```
