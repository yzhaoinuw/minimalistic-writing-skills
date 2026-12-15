# minimalistic-writing-skills

Claude Code skills for writing: reports, READMEs and other documents, in a lean, plain style.

| Skill | Use it for |
|---|---|
| [`analysis-reports`](skills/analysis-reports/SKILL.md) | An analysis repo that reports to a collaborator: the reports folder, the layout of a report, how to write it, the background doc. |

## Install

Claude Code finds skills in `~/.claude/skills/`. Link each skill you want active, so edits here take effect
everywhere; a skill left unlinked stays invisible:

```
ln -s <path to this repo>/skills/<skill> ~/.claude/skills/<skill>
```

Once linked, Claude loads a skill when a task fits its description, or you call it with `/<skill>`.

## Use in a project

Keep project-specific facts in the project's `AGENTS.md`, and point to the skill from there, with the path, so
agents that don't load skills can still read it:

```
- **Reports:** follow the `analysis-reports` skill
  (`<path to this repo>/skills/analysis-reports/SKILL.md`).
```
