# Next Steps

Use this checklist alongside `work_log.md`.

## Currently Hot

Active threads — read these first to know what work is in flight:

- [User review of the first version](#user-review-of-the-first-version-claude-opus-5-5) — second round committed (2026-12-15); waiting on the user's read.
- [`readmes` skill, first sketch](#readmes-skill-first-sketch-claude-opus-5-5) — committed 2026-12-15; waiting on the user's read.
- Issue #1 (`analysis-reports` gaps, plus the data overview report) — applied 2026-12-18; close the issue once committed. Follow-up in `ne-pain-analysis`, only when asked: move the albumin report's "Data checks on the raw recordings" appendix into a `reports/data_overview.md` (claude-opus-5-5).
- Shared guiding principle (`principles.md`, copied into each skill) — committed in `9e7ce54` (2026-12-15) after the user approved the wording; refine it through real use (claude-opus-5-5).

When an agent (or human) creates or significantly updates a thread/plan here, include model + version, effort/thinking mode, and token budget (if known) in parentheses after the thread name or at the end of the status line, using the same compact convention as `work_log.md`.

## User review of the first version (claude-opus-5-5)

Status: the user's second-round changes (guiding principle, method placement, line of reasoning, background doc, points mined from sibling repos) are committed in `9e07b9d`; waiting on the user's read.

The repo holds one skill, `analysis-reports`, drawn from `capillary-CO2-analysis`. The user said there is more work to do on it before it is installed.

Remaining work:

- Apply the user's review of `skills/analysis-reports/` and the treaty docs.
- The "line of reasoning" rule in `writing.md` is a first cut; refine it with the user on a real report.
- Possible later skill: how to word short replies to a PI (one or two plain sentences per question, no unexplained terms). Left out for now at the user's request.
- Install: link `skills/analysis-reports` into `~/.claude/skills/` — only when the user says so.
- Then shrink the Reports bullet in `capillary-CO2-analysis/AGENTS.md` to a pointer to the skill, keeping only that project's facts there.

## `readmes` skill, first sketch (claude-opus-5-5)

Status: `skills/readmes/SKILL.md` committed as a sketch, from agent_collab_treaty issue #19 (closed there as out of scope). Not installed.

Remaining work:

- The user's read of the sketch; refine it on a real README trim.
- Install: link `skills/readmes` into `~/.claude/skills/`, only when the user says so.

## Background / Paused

Sections below this line are older threads kept for context. They're not the current focus, but recording the state they were left in saves the next agent from re-deriving it.

None yet.
