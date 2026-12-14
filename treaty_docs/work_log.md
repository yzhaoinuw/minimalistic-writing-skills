# Work Log

Prepend new session notes to the top of this file.

Rotation policy: the live log holds at most the **5 most recent unique calendar dates**. When a new date would push the file past 5 unique dates, move the oldest 5 dates as a chunk into a new file at `work_log_archive/work_log_<earliest>_to_<latest>.md`. The live file always holds at most 5 unique dates; each archive file always holds exactly 5.

If today's date already has a `## YYYY-MM-DD` header at the top, add a new `###` session subsection under it rather than starting a second `## YYYY-MM-DD` header for the same date.

Update this log at the end of any substantive work session unless the user explicitly asks not to document it. **The log records decisions about the project, not the content of the work produced** — the diff already says what changed. See [Work Log Discipline](treaty_conventions.md#work-log-discipline) for what counts as substantive and what to skip.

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
