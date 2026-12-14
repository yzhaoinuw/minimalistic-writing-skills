# analysis-report-skill

A Claude Code skill, `analysis-reports`: conventions for analysis write-ups meant for a collaborator, and the
analysis habits behind them. Drawn from `capillary-CO2-analysis`; meant to be reused across analysis projects.

- [`analysis-reports/SKILL.md`](analysis-reports/SKILL.md): the rules.
- [`analysis-reports/report_template.md`](analysis-reports/report_template.md): a skeleton for a new report.

## Install

Link the skill folder into your personal skills, so edits here take effect everywhere:

```
ln -s /gpfs/fs3/archive/dkell12_lab/BrainFlowZZZ/Yue/analysis-report-skill/analysis-reports ~/.claude/skills/analysis-reports
```

## Use in a project

Keep project-specific facts in the project's `AGENTS.md`, and point to the skill from there, with the path, so
agents that don't load skills can still read it:

```
- **Reports:** follow the `analysis-reports` skill
  (`/gpfs/fs3/archive/dkell12_lab/BrainFlowZZZ/Yue/analysis-report-skill/analysis-reports/SKILL.md`).
```
