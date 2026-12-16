# Guidelines and Tips for Agents

This file is the first thing any agent (Claude, Codex, or other) should read when joining a session on this repo. It defines the runtime, the common tasks, the conventions, and the project-specific reminders.

**Keep this file lean — aim for under 150 lines.** It is a quick-reference map, not a manual: when a topic needs more than a few tight lines, put the detail in the doc it points to and link there instead of growing this file. Generic treaty mechanics already live in [`treaty_docs/treaty_conventions.md`](treaty_docs/treaty_conventions.md); keep this file for the answers specific to *this* project.

## Startup Rule

At the beginning of a new chat or agent session for this project, read this file first and do not automatically read every markdown file in the repository. Use the [Documentation](#documentation) map below to decide which other files are relevant to the current task.

## Runtime Environment

This repo is Markdown only: no code, no environment to activate. The only tools are:

- **Treaty CLI:** `treaty` (the `agent-collab-treaty` package), for `treaty validate .`. On the lab's HPC cluster it has its own venv: `~/.local/venvs/treaty/bin/treaty`.
- **Git:** on the cluster's RHEL 9 nodes, `module load git/2.50.1` first.

## Common Tasks

Short recipes for the things you'll usually do in a session.

Add a skill: create `skills/<name>/SKILL.md` (frontmatter `name: <name>` and a `description`), open it with the shared guiding principle copied from `principles.md`, add any files it links to, and add a row to the table in `README.md`.

Try a skill in Claude Code by linking it into the personal skills folder (only when the user asks; it makes the skill live in every session):

```
ln -s "$PWD/skills/<name>" ~/.claude/skills/<name>
```

Verify the repo is in good shape — the CI-equivalent check:

```
treaty validate .
```

Pre-flight checklist before committing:

- Verification is green (matches the CI check job): `treaty validate .`
- Each `skills/<name>/SKILL.md` has frontmatter whose `name` matches its folder, and every skill is listed in `README.md`.
- Each skill's guiding principle still matches `principles.md` word for word.
- Relative links inside a skill still resolve (skills are used from a symlink, so links must stay within the skill folder).
- A new `treaty_docs/work_log.md` entry records the decisions made and the verification commands actually run — see [When To Update Treaty Docs](#when-to-update-treaty-docs).

## When To Update Treaty Docs

At the end of any substantive work session, prepend an entry to `treaty_docs/work_log.md` and bring `treaty_docs/next_steps.md` in line with it — unless the user asks you not to document it, says it is off the book, or the exchange was clearly trivial.

The rule that decides what goes in: **the work log records decisions about the project, not the content of the work produced.** The work itself is already in version control; the reasoning behind it is not. See [Work Log Discipline](treaty_docs/treaty_conventions.md#work-log-discipline) for what counts as substantive, what to skip, and how an entry is structured.

## Branch Handoff Discipline

Before switching away from an experimental or feature branch, fully resolve the work on that branch: confirm it holds all intended changes, that they are committed, and whether the user expects them merged, pushed, or intentionally parked.

Do not switch to the integration branch (`main`) or start new work elsewhere while important experimental-branch changes are only local, unmerged, or unverified. Pre-switch checks and the recovery procedure: [Branch Handoff](treaty_docs/treaty_conventions.md#branch-handoff).

## Updating The Treaty

Pulling upstream treaty refinements into this project is a maintainer's call — only do it when asked, and note it is distinct from updating `treaty_docs/work_log.md` / `treaty_docs/next_steps.md` content (above).

`treaty diff` shows this project's section-level drift from the template version it is pinned to; `treaty update --dry-run` previews the merge; `treaty update` applies it as a three-way merge and can leave conflict markers to resolve. Procedure: [Updating The Treaty](treaty_docs/treaty_conventions.md#updating-the-treaty).

## Documentation

Read these documents only as needed. The map below names each file and when it's worth opening.

- `treaty_docs/treaty_conventions.md` — the generic treaty mechanics: work-log criteria and structure, dated-entry and rotation rules, branch handoff, and how `treaty update` behaves. Maintained upstream — prefer not to edit it.
- `treaty_docs/work_log.md` and `treaty_docs/work_log_archive/` — recent implementation history, decisions, experiment outcomes, and verification breadcrumbs. Default to reading the two most recent dated entries; find anchors with `rg -n '^## [0-9]{4}-[0-9]{2}-[0-9]{2}' treaty_docs/work_log.md`.
- `treaty_docs/next_steps.md` — unfinished work from previous sessions. The "Currently Hot" pointer at the top names the active threads; read it first.
- `project_overview.md` — codebase structure, for onboarding or when a task touches an unfamiliar area. "What Looks Active vs. Legacy" and "Authored vs. Derived" are the two maps to check before editing anything.
- `README.md` — reader-facing: the table of skills, how to install one, how a project points to one.
- `skills/<name>/SKILL.md` — the skills themselves; open only the one the task is about.

The same anchor-grep pattern works for any structured Markdown doc in the repo — `grep -n '^## ' <file>` for the section map, then a targeted slice read rather than loading the whole file.

## Commit Message Guidelines

- A short title line.
- A short body with flat bullet points when a commit bundles several user-requested changes.
- Bullets describe high-level added or changed behavior, not implementation details. For feature commits, mention only the user-facing behavior.
- Do not mention tests, docs, project memory updates, or behind-the-scenes implementation in a feature commit message unless that internal work is itself the commit's main purpose.

## Git Ownership Note

If Git reports a "detected dubious ownership" warning for this repo, mark the repository as safe rather than changing OS-level ownership:

```
git config --global --add safe.directory <absolute path to this repo>
```

Use forward slashes on Windows (`C:/path/to/repo`); quote the path on macOS / Linux (`"$HOME/path/to/repo"`).

## Project-Specific Reminders

Add domain-specific gotchas here. These are the things that aren't obvious from reading the code and that an agent would otherwise have to learn the hard way. This section, plus Runtime Environment and Common Tasks above, is where your project's own conventions belong — adding sections here always merges cleanly on `treaty update`.

- **Scope: writing only.** The skills record the user's preferences for putting results and ideas in writing (reports, READMEs, other documents), not how to do an analysis. A rule belongs here only if it is about the text: what goes where, how it is phrased, what it must state. Fixing a definition once and citing it is writing; choosing the statistical test is not.
- **Minimalistic, in content and in form.** Each `SKILL.md` stays short (aim for under ~100 lines); put longer material, such as templates, in files next to it and link them. A rule earns its place by changing what gets written; drop rules that most agents already follow.
- **The `description` is the trigger.** Claude loads a skill from its frontmatter `description` alone, so it must say plainly when to use the skill. Keep the descriptions of different skills from overlapping.
- **Generic, and public.** The remote is public. Skills hold no project facts, data, collaborators' names or cluster paths; examples are generic ("the PI's cut-off"). Project specifics stay in each project's own `AGENTS.md`, which points to the skill.
- **One guiding principle for all skills.** `principles.md` is the source; each `SKILL.md` carries a verbatim copy, then a line on its own reader. Edit `principles.md` first, then every copy. How a document is structured (a report's argument, a guide's steps) stays in each skill, by the user's choice.
- **Where the rules come from.** `analysis-reports` was drawn from the user's `capillary-CO2-analysis` project (its reports and their conventions); `readmes` from a README trim of `sleep_scoring` (agent_collab_treaty issue #19). When the user states a new writing preference in any project, the skill that covers it is where it lasts.
