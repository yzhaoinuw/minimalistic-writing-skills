# Project Overview

This document orients a new agent (or human collaborator) to the codebase. It's the single most valuable artifact for getting useful work done quickly. Keep it current — when the active code path changes, update the relevant sections here.

## What This Repo Is

A collection of agent skills that record one person's preferences for writing: analysis reports, READMEs and other documents, in a lean, plain style. It holds no code. Each skill is a folder of Markdown under `skills/`, in the open Agent Skills (`SKILL.md`) format. An agent uses a skill once its folder is linked into that agent's skills folder (`~/.claude/skills/` for Claude Code); any agent can also be pointed at a `SKILL.md` from a project's `AGENTS.md`.

## Active Runtime Path

There is no app. The path from "skill exists" to "skill is used":

### 1. Skill file

[`skills/<name>/SKILL.md`](skills/)

- Frontmatter: `name` (matches the folder) and `description` (when to use it).
- Body: the rules, linking to any other files in the same folder.

### 2. Discovery

- An agent that supports skills lists every skill linked into its skills folder by name and description at session start, and loads the full `SKILL.md` when a task fits the description. Claude Code reads `~/.claude/skills/` and also runs a skill on `/<name>`; other agents have their own folders.
- A project's `AGENTS.md` can point to the `SKILL.md` path, so agents that don't load skills read it directly.

## Repo Structure Map

```text
minimalistic-writing-skills/
|- AGENTS.md                 agent quick reference (start here)
|- CLAUDE.md                 points Claude Code to AGENTS.md
|- project_overview.md
|- README.md                 reader-facing: the skills, install, use
|- principles.md             the guiding principle every skill copies
|- .copier-answers.yml       treaty template answers and version pin
|- treaty_docs/
|  |- treaty_conventions.md
|  |- next_steps.md
|  |- work_log.md
|  |- work_log_archive/
|- skills/
|  |- analysis-reports/
|  |  |- SKILL.md            conventions for analysis write-ups for a collaborator
|  |  |- report_template.md  skeleton of one report
|  |  |- writing.md          rules for the text of a report
|  |  |- background_doc.md   the plain-terms background doc
|  |- readmes/
|  |  |- SKILL.md            conventions for READMEs and setup/usage guides
```

## What Looks Active vs. Legacy

Everything in the repo is active; there is no legacy copy.

### Active / relevant now

- [`skills/analysis-reports/SKILL.md`](skills/analysis-reports/SKILL.md)
- [`skills/analysis-reports/report_template.md`](skills/analysis-reports/report_template.md)
- [`skills/readmes/SKILL.md`](skills/readmes/SKILL.md)

## Authored vs. Derived

### Authored — hand-edit these

- Everything under `skills/` (except the guiding-principle sections, copied from `principles.md`), `principles.md`, `README.md`, `AGENTS.md`, `project_overview.md`, `treaty_docs/work_log.md`, `treaty_docs/next_steps.md`.

### Derived — never hand-edit; regenerate instead

- [`.copier-answers.yml`](.copier-answers.yml) — written by `treaty init` / `treaty update`.
- [`treaty_docs/treaty_conventions.md`](treaty_docs/treaty_conventions.md), [`treaty_docs/README.md`](treaty_docs/README.md), [`treaty_docs/work_log_archive/README.md`](treaty_docs/work_log_archive/README.md) — maintained upstream; `treaty update` keeps them current.

## Tests And Fixtures

No tests. `treaty validate .` checks the treaty docs; the pre-flight checklist in `AGENTS.md` covers the skills (frontmatter, README table, links).

## Practical Mental Model

If you only want to understand the current product, read files in this order:

1. [`README.md`](README.md)
2. [`AGENTS.md`](AGENTS.md), Project-Specific Reminders: what belongs in a skill here
3. [`skills/analysis-reports/SKILL.md`](skills/analysis-reports/SKILL.md)

## Questions Worth Clarifying Later

- Whether to package the repo as a Claude Code plugin (one install for all skills, names prefixed with the plugin's) once the skills settle or are shared.
- Which writing preferences become the next skills (e.g. project docs).
- Whether more shared rules belong in `principles.md`, or whether a plugin build could include it instead of copying it into each skill.
