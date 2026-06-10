# Obsidian CLI Project Workflows

Use these examples after replacing `<vault>`, `<Project>`, and dates.

## Local introspection

```powershell
obsidian version
obsidian vaults verbose
obsidian help
obsidian help tasks
obsidian help property:set
obsidian help search:context
```

## Project entry page

```powershell
obsidian vault="<vault>" create path="Projects/<Project>/<Project>.md" content="# <Project>\n\nstatus:: active\ntype:: project\nowner:: \nreviewed:: false\n\n## 目标\n\n\n## 当前重点\n\n- [ ] \n\n## 风险\n\n\n## 关键链接\n\n- [[Projects/<Project>/Tasks]]\n" open
```

```powershell
obsidian vault="<vault>" property:set path="Projects/<Project>/<Project>.md" name=status value=active type=text
obsidian vault="<vault>" property:set path="Projects/<Project>/<Project>.md" name=type value=project type=text
obsidian vault="<vault>" property:set path="Projects/<Project>/<Project>.md" name=reviewed value=false type=checkbox
obsidian vault="<vault>" bookmark file="Projects/<Project>/<Project>.md" title="<Project>"
```

## Daily project log

```powershell
obsidian vault="<vault>" daily:append content="\n## <Project>\n\n### 今天推进\n\n- \n\n### 决策\n\n- \n\n### 风险/阻塞\n\n- \n\n### 知识沉淀\n\n- \n\n### 明天\n\n- [ ] \n" open
```

## Dedicated project log

```powershell
obsidian vault="<vault>" create path="Projects/<Project>/Logs/2026-06-05.md" content="# 2026-06-05 <Project> 日志\n\nproject:: [[<Project>]]\ntype:: log\nstatus:: active\n\n## 今日目标\n\n- \n\n## 进展\n\n- \n\n## 问题\n\n- \n\n## 决策\n\n- \n\n## 知识沉淀\n\n- \n\n## 下一步\n\n- [ ] \n" open
```

Append progress or tasks:

```powershell
obsidian vault="<vault>" append path="Projects/<Project>/Logs/2026-06-05.md" content="- 完成接口方案初稿"
obsidian vault="<vault>" append path="Projects/<Project>/Logs/2026-06-05.md" content="- [ ] 和相关方确认验收口径"
```

## Tasks

```powershell
obsidian vault="<vault>" tasks todo verbose
obsidian vault="<vault>" tasks path="Projects/<Project>" todo verbose
obsidian vault="<vault>" tasks path="Projects/<Project>" todo format=json
obsidian vault="<vault>" tasks daily verbose
```

Update a task after locating its `path.md:line` reference:

```powershell
obsidian vault="<vault>" task ref="Projects/<Project>/Tasks.md:8" toggle
obsidian vault="<vault>" task ref="Projects/<Project>/Tasks.md:8" done
obsidian vault="<vault>" task ref="Projects/<Project>/Tasks.md:8" status="/"
```

## Meeting note

```powershell
obsidian vault="<vault>" create path="Projects/<Project>/Meetings/2026-06-05-sync.md" content="# 2026-06-05 <Project> Sync\n\nproject:: [[<Project>]]\ntype:: meeting\n\n## 参会人\n\n- \n\n## 议题\n\n- \n\n## 结论\n\n- \n\n## Action Items\n\n- [ ] \n" open
```

## Decision record

```powershell
obsidian vault="<vault>" create path="Projects/<Project>/Decisions/2026-06-05-decision.md" content="# 决策：<title>\n\nproject:: [[<Project>]]\ntype:: decision\nstatus:: accepted\n\n## 背景\n\n\n## 选项\n\n\n## 决策\n\n\n## 影响\n\n\n## 后续动作\n\n- [ ] \n" open
```

## Knowledge note

```powershell
obsidian vault="<vault>" create path="Projects/<Project>/Knowledge/<topic>.md" content="# <topic>\n\nproject:: [[<Project>]]\ntype:: knowledge\nstatus:: draft\nreviewed:: false\n\n## 背景\n\n\n## 结论\n\n\n## 适用场景\n\n\n## 示例\n\n\n## 相关链接\n\n- [[<Project>]]\n" open
```

Find knowledge:

```powershell
obsidian vault="<vault>" search query="type:: knowledge" path="Projects/<Project>"
obsidian vault="<vault>" search:context query="<keyword>" path="Projects/<Project>/Knowledge"
```

## Reviews

Daily start:

```powershell
obsidian vault="<vault>" daily
obsidian vault="<vault>" tasks todo verbose
obsidian vault="<vault>" search:context query="阻塞" path="Projects"
obsidian vault="<vault>" search:context query="风险" path="Projects"
```

Daily close:

```powershell
obsidian vault="<vault>" tasks daily verbose
obsidian vault="<vault>" daily:append content="\n## 收尾\n\n### 完成\n\n- \n\n### 明天第一件事\n\n- [ ] \n"
```

Weekly project review:

```powershell
obsidian vault="<vault>" search:context query="status:: active" path="Projects"
obsidian vault="<vault>" tasks path="Projects" todo verbose
obsidian vault="<vault>" search:context query="决策" path="Projects"
obsidian vault="<vault>" search:context query="知识沉淀" path="Projects"
```

Vault maintenance:

```powershell
obsidian vault="<vault>" unresolved counts verbose
obsidian vault="<vault>" orphans total
obsidian vault="<vault>" deadends total
obsidian vault="<vault>" tags counts sort=count
```

## Bases

If the user uses Obsidian Bases:

```powershell
obsidian vault="<vault>" bases
obsidian vault="<vault>" base:views path="Projects/Projects.base"
obsidian vault="<vault>" base:query path="Projects/Projects.base" view="Active Projects" format=md
obsidian vault="<vault>" base:create path="Projects/Projects.base" view="Active Projects" name="<Project>" content="# <Project>\n\nstatus:: active\n" open
```

