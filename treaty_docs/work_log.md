# Work Log

Prepend new session notes to the top of this file.

Rotation policy: the live log holds at most the **5 most recent unique calendar dates**. When a new date would push the file past 5 unique dates, move the oldest 5 dates as a chunk into a new file at `work_log_archive/work_log_<earliest>_to_<latest>.md`. The live file always holds at most 5 unique dates; each archive file always holds exactly 5.

If today's date already has a `## YYYY-MM-DD` header at the top, add a new `###` session subsection under it rather than starting a second `## YYYY-MM-DD` header for the same date.

Update this log at the end of any substantive work session unless the user explicitly asks not to document it. **The log records decisions about the project, not the content of the work produced** — the diff already says what changed. See [Work Log Discipline](treaty_conventions.md#work-log-discipline) for what counts as substantive and what to skip.

## 2026-12-18

### Issue #1: three gaps in `analysis-reports`, and a data overview report (claude-opus-5-5)

- Request (user): act on issue #1, filed after applying the skill to `ne-pain-analysis` (splitting one dated report into two living ones).
- Decision: splitting, merging or renaming a report whose content is still current is a restructure (`git mv`), not a supersession; archiving it would leave a third copy of current numbers.
- Decision (user): findings that answer no report's question (data-quality facts, one-off answers about the data) go in a new standing report, `reports/data_overview.md`, written before the question reports. It checks the data against what the collaborator said, shows the raw data, and lists quirks and bugs. Rejected: the appendix of whichever report found them (hard to find), and a new section in the background doc (that doc holds no numbers). Named "overview", not "exploration", so it reads as describing the data, not hunting for results; it doesn't compare groups, which keeps it apart from the question reports. Model: the first half of `capillary-CO2-analysis/reports/capillary_diam_response.md` (per-mouse time courses, counts).
- Decision: the background doc's "what we don't know yet" moves to the overview's Questions, so each open fact keeps one copy; the background doc now covers the experiment as designed, the overview the data as recorded.
- Decision (user): plotting every animal or session is the agent's call; when there are too many, plot one example per type and say how they were picked, or ask the user.
- Decision: "terms explained" entries are numbered `####` headings linked by a superscript number; footnotes are dropped from the skill, since GitHub renders them at the end of the page, away from their heading.
- Verification:
  - `treaty validate .` passed; `SKILL.md` is 99 lines.

## 2026-12-17

### Two rules in `writing.md` (claude-opus-5-5)

- Decision (user): drop the rule on table units (fold change, not log2): too specific and too obvious. It came in with the rules mined from past analysis repos (`9e07b9d`), with no recorded source.
- Decision (user): drop the pronoun rule; not important enough for the skill.
- Verification:
  - `treaty validate .` passed.

## 2026-12-16

### The repo is for agents in general, not only Claude Code (claude-opus-5-5)

- Request (user): describe the repo as skills for AI agents in general, not Claude skills.
- Decision: the `SKILL.md` folder format is an open standard (Agent Skills, Dec 2025) read by Codex, Gemini CLI, Copilot, Cursor and others, so the skills need no change; only where each agent looks for skills differs. The README gives Claude Code's folder as the one example and sends readers to their agent's docs for the rest, since sources disagree on some paths (e.g. Codex).
- Verification:
  - `treaty validate .` passed.

## 2026-12-15

### One guiding principle shared by all skills (claude-opus-5-5)

- Request (user): the core philosophy (a reader with a short attention span who doesn't read between the lines, so every point is spelled out) should be shared by every writing skill, not live only in `analysis-reports`.
- Decision: the source is `principles.md` at the repo root, and each `SKILL.md` carries a verbatim copy, followed by a line on its own reader. Rejected: a separate principles skill (Claude loads skills one at a time by description, so it may not load alongside) and a symlink inside each skill folder (breaks if a skill is copied or packaged, and the agent may never open the link). This replaces the earlier plan to pull out a shared skill only once a third skill needs it.
- Decision (user): the shared principle leaves out how the text is structured. A report follows an argument and a guide follows steps, so each skill handles that in its own context.
- Rules the principle now covers were removed from the skills: current state only (both), one name per thing and point before the evidence (`writing.md`).
- Verification:
  - `treaty validate .` passed; the principle in both `SKILL.md` files matches `principles.md` word for word (checked with a script).

### Second skill, readmes, from agent_collab_treaty #19 (claude-opus-5-5)

- Request (user): README-writing guidance proposed for the treaty (agent_collab_treaty issue #19) is writing style and preference, not agent collaboration, so it belongs here. The issue is closed there and points to this skill.
- Decision: its own skill rather than a part of `analysis-reports`. The reader differs (a user deciding whether to bother, then following steps, vs. a collaborator following an argument), and so does the trigger, so the two descriptions don't overlap.
- Evidence behind the rules, from the issue: trimming `sleep_scoring`'s README took it from 1824 to 1411 words and its Install section from 117 to 53 lines, with nothing lost that a user acts on. Two of the cut passages had been wrong for months, which is why the skill makes checking claims against the code a rule rather than a tip.
- Decision: repeat the two rules shared with `analysis-reports/writing.md` instead of linking them, since a skill can't link outside its folder. Pull out a shared skill only if a third one needs them.
- First sketch, not installed; the user has not yet reviewed the wording.
- Verification:
  - `treaty validate .` passed; frontmatter `name: readmes` matches the folder; the skill links to no other file.

### Guiding principle, method placement, line of reasoning, background doc (claude-opus-5-5)

- Request (user): mine the past analysis repos in `Yue/` for writing preferences; stress the guiding principle; set where methods go; spell out the logic of a report.
- Scraped the reports, `AGENTS.md` reminders and work logs of five sibling analysis repos. The user accepted 10 writing points (takeaway before evidence, neutral headings, terms-explained appendix, literal names, claims at the evidence's strength, basis for arbitrary choices, plain statistics, one name per thing, figure discipline, lean follow-up reports). Left out: how to word replies to the PI (the user's call, for now), and rules that are about the analysis (report a scan rather than a best window; call an outlier, don't exclude it).
- Decision (user): the guiding principle leads the skill: an executive report, plain and direct, for a sharp reader with a short attention span who doesn't read between the lines and doesn't want to be led around.
- Decision (user): the purpose leads the report and the Summary is the first section. A method gets its own Methodology section when it is a large, key part the questions don't imply; a standard practice the reader may not know (e.g. Holm) gets an appendix entry or footnote; when unsure, ask the user.
- Decision (user): what matters is the flow of the argument, not connective words: what is given, what we set out to show, how we get there, any blocker and its workaround and why. Logical connectives only where the link isn't plain. The user may refine this through real use.
- Decision (user): the skill covers preparing a report-oriented repo, not only a report, so the plain-terms background doc (`experiment_background.md` / `background.md` in sibling repos) is in scope. Kept in `analysis-reports` rather than a new skill.
- Decision: the writing rules move to `writing.md` and the background doc to `background_doc.md`, so `SKILL.md` stays under ~100 lines; the skill keeps its name.
- Verification:
  - `treaty validate .` passed.

## 2026-12-14

### Set up the repo and the first skill, analysis-reports (claude-opus-5-5)

- Request (user): turn the report conventions from `capillary-CO2-analysis` into something reusable across analysis projects.
- Decision: a skill rather than more treaty text: the rules matter only when writing a report, so they load on demand instead of in every session, and `AGENTS.md` stays lean. Hard rules that agents already follow (e.g. keep source data out of git) are not worth adding anywhere.
- Decision: one repo for many skills, not one per skill; split a skill out only if it gets a different audience, real code, or a co-owner. Skills sit under `skills/<name>/` and are linked one by one into `~/.claude/skills/`; a plugin can come later.
- Decision (user): the name `minimalistic-writing-skills` and its scope: writing preferences only. Rules on how to do an analysis (nested statistics, matched controls, never reassigning groups by response) were dropped; rules on what a report must state were kept: define once and cite, assumptions in the appendix, counts at the independent unit.
- Decision (user): methods go after the results, either in an end appendix or in a separate Methodology section, whichever suits the report.
- Made public examples generic: no collaborator names or cluster paths in the skills or the README.
- Not installed yet, at the user's request.
- Verification:
  - `treaty validate .` passed.

<!--
Each session entry follows this shape:

## YYYY-MM-DD

### Short title for what was done (model + version, effort/thinking mode, token budget if known)

- bullet describing what was added or changed
- another bullet — keep them high-level and user/agent-facing, not implementation play-by-play
- if relevant, intended profiling signal or measurement:
  - what to look for in logs / output
  - what numbers were observed
- Verification:
  - the exact command(s) that were actually run
  - what passed / what was confirmed

Model / effort / token info goes in the parentheses after the `###` title when available from the system. Use whatever the model or interface actually reports — do not estimate or hallucinate. Omit any field that the interface does not surface.

- **Model**: the version string the interface reports (e.g. `grok-4.3`, `gpt-4o`, `claude-opus-4-7`).
- **Effort / thinking mode**: the effort knob the interface reports (e.g. `high`, `low`, `extended thinking`). Omit if no such knob exists or its setting is not surfaced.
- **Token budget**: **output tokens for the session** (output + thinking/reasoning tokens for models that report them separately, e.g. Claude with extended thinking). This is the cleanest cross-agent proxy for "amount produced." Omit if the interface does not surface a count.

Purely human-driven work can use `(human)`. Mixed human + agent sessions can combine them, e.g. `(human + grok-4.3, high)`.

Keep the parenthetical compact. Examples:
- `(grok-4.3, high, ~18k out)`
- `(gpt-4o, high, ~22k out)`
- `(claude-opus-4-7, extended thinking, ~30k out)`
- `(grok-4.3, low)`

Newest entry goes on top. If the session did multiple distinct pieces of work, use multiple `###` subsections under one `##` date header.
-->
