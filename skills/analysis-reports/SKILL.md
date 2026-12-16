---
name: analysis-reports
description: Conventions for a data-analysis repo whose output is write-ups for a collaborator (PI, experimenter, co-author). Use when writing, revising, restructuring or archiving such a report, its definitions supplement or the reports index, or when writing the project's background doc.
---

# Analysis reports

Rules for the write-ups an analysis project hands to the people who own the question. Project-specific facts
(who the collaborator is, cut-offs, group assignments) live in the project's `AGENTS.md`; these rules are the
generic part. Where they disagree, the project's `AGENTS.md` wins.

## The guiding principle

Write for someone reading absent-mindedly, who will drift to something else unless the doc shows a clear path to
the answers to their questions. Their attention has to be earned, and they won't work out what you leave unsaid. So:

- **Say every point outright,** including what a step implies. If the reader has to infer it, they'll miss it.
- **The point before the detail:** each section, table or figure opens with what it shows or what to do.
- **Cut what the reader doesn't need.**
- **Plain words, one name per thing, current state only** (no "previously", "now supports" or revision notes).

Every rule in a skill serves this principle; when a rule and the principle clash, follow the principle.

Here the reader is a sharp scientist who doesn't like to be led around: write an executive report, in the order
the argument needs.

## The reports folder

- **Living reports, one per purpose.** Keep a small set under `reports/`, each owning one question (e.g. the
  measurements, the feature definitions, a comparison, the correlations). When new data or answers arrive,
  **update the report that owns the question** instead of adding a new one. A report that builds on another
  covers only what is new and links back for the shared data and methods.
- **No date in a live report's name.** Its first line says when it was last revised; the history is in git and
  the work log.
- **Archive, don't delete.** A superseded report moves to `reports/archived/` with a date added to its name
  (frozen snapshots; several versions may sit side by side). Nothing links to it as current.
- **`reports/README.md` is for readers only:** a one-paragraph intro, a table of the reports and their purpose,
  one line on `archived/`. Notes for agents and maintainers go in `AGENTS.md`, not there.
- When restructuring a report, keep heading text the same where you can, so anchor links from other reports and
  docs don't break.
- **A background doc beside the reports:** see [background_doc.md](background_doc.md).

## Layout of one report

Start from [report_template.md](report_template.md). In order:

1. **Title as the question or the subject**, in plain words.
2. **An italic first line:** `Last revised <date>.`, the code that produced it, the results files its numbers
   come from, and its status if preliminary (what blocks the rest, with a link).
3. **The purpose, as the leading paragraph:** what the report is for, and what can't be answered yet and why,
   ending in a numbered list of the questions it answers.
4. **Summary, the first section:** bullets, each tagged with the number of the question it answers, e.g.
   `**(2) Short claim.**` Definitions the whole report rests on come first. Then the key figure.
5. **Results:** figures and results together, uninterrupted.
6. **Methodology** (when needed): see [where a method goes](#where-a-method-goes).
7. **Caveats:** what limits the conclusions (small groups, confounds, assumptions they rest on).
8. **Questions** for the collaborator or experimenter: numbered, each self-contained, with the session or item
   it is about and what answer would change.
9. **Appendix:** assumptions made to run the analysis, the reasoning behind rules and thresholds (e.g.
   false-alarm rates), model formulas, terms explained, what is left out and why, data problems found. Side
   checks (a sensitivity analysis, a second site) get their own lettered appendix saying what the check is, why
   it was run and how to read it.

**Headings name the content, not a slant on it** ("Results", "Methodology", not "The six answers" or "Two
traps"), so the reader sees the structure and can anticipate what comes next.

### Where a method goes

- **Its own Methodology section** when the method is a large, key part of the work that the questions don't
  already imply (e.g. a mixed model chosen to correlate features with covariates).
- **A short entry in the appendix** (a "terms explained" entry linked from the term's first use, or a
  footnote) for a standard practice the reader may not know, such as the Holm correction. Skip what every
  reader knows (p-values, SEM, a t-test).
- **When unsure which, ask the user** rather than decide silently.

## Writing

The rules for the text itself, including how to lay out the line of reasoning: [writing.md](writing.md). Read it
before writing or revising a report.

## Definitions, assumptions and counts

- **Define once, cite everywhere.** Each term the reports rest on (a feature such as onset or peak, a reference
  time, a cut-off) is defined in one place, with the evidence for the choice: a definitions supplement, or the
  report that owns it. Other reports link there instead of restating it, and never redefine it.
- **Assumptions go in the appendix.** Every decision made to run the analysis without the data owner's answer
  (a group assignment, an exclusion, a threshold) is a numbered assumption: what was decided, whose call it was
  and when. The matching question goes under Questions, and Caveats say which conclusions hinge on it. Say who
  advised each exclusion.
- **Explain choices that look arbitrary** (a window length, a 3-point average): their basis, or plainly that
  it was a convenience pick.
- **Give counts at the independent unit.** Pair the number of animals with the nested count ("5 animals, 134
  capillaries"), and say in Caveats where the statistics only approximate that unit.
