# minimalistic-writing-skills

Agent skills for writing: reports, READMEs and other documents, in a lean, plain style. Each skill is a
`SKILL.md` folder in the open [Agent Skills](https://agentskills.io) format, which Claude Code, Codex, Gemini CLI,
GitHub Copilot, Cursor and other agents read.

All the skills share one guiding principle, in [principles.md](principles.md): write for someone reading
absent-mindedly: earn their attention with a clear path to their answers, and say every point outright.

| Skill | Use it for |
|---|---|
| [`analysis-reports`](skills/analysis-reports/SKILL.md) | An analysis repo that reports to a collaborator: the reports folder, the data overview, the layout of a report, how to write it, the background doc. |
| [`readmes`](skills/readmes/SKILL.md) | A README or setup/usage guide for the people who install and use a project: what goes first, what to leave out, keeping it true. |

## Install

Link each skill you want active into your agent's skills folder, so edits here take effect everywhere; a skill
left unlinked stays invisible. Each agent has its own folder; for Claude Code it is `~/.claude/skills/`:

```
ln -s <path to this repo>/skills/<skill> ~/.claude/skills/<skill>
```

For another agent, find its skills folder in its docs and link the skill there the same way. Once linked, the agent
loads a skill when a task fits its description.

## Use in a project

Keep project-specific facts in the project's `AGENTS.md`, and point to the skill from there, with the path, so
agents that don't load skills can still read it:

```
- **Reports:** follow the `analysis-reports` skill
  (`<path to this repo>/skills/analysis-reports/SKILL.md`).
```
