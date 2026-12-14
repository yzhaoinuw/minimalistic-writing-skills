---
name: analysis-reports
description: Conventions for analysis write-ups meant for a collaborator (PI, experimenter, co-author) in a data-analysis repo. Use when writing, revising, restructuring or archiving such a report, or when planning the analysis behind one (statistical unit, controls, exclusions, feature definitions, decisions made without the data owner).
---

# Analysis reports

Rules for the write-ups an analysis project hands to the people who own the question. Project-specific facts
(who the collaborator is, cut-offs, group assignments) live in the project's `AGENTS.md`; these rules are the
generic part. Where they disagree, the project's `AGENTS.md` wins.

## The reports folder

- **Living reports, one per purpose.** Keep a small set under `reports/`, each owning one question (e.g. the
  measurements, the feature definitions, a comparison, the correlations). When new data or answers arrive,
  **update the report that owns the question** instead of adding a new one.
- **No date in a live report's name.** Its first line says when it was last revised; the history is in git and
  the work log.
- **Archive, don't delete.** A superseded report moves to `reports/archived/` with a date added to its name
  (frozen snapshots; several versions may sit side by side). Nothing links to it as current.
- **`reports/README.md` is for readers only:** a one-paragraph intro, a table of the reports and their purpose,
  one line on `archived/`. Notes for agents and maintainers go in `AGENTS.md`, not there.
- When restructuring a report, keep heading text the same where you can, so anchor links from other reports and
  docs don't break.

## Layout of one report

Start from [report_template.md](report_template.md). In order:

1. **Title as the question or the subject**, in plain words.
2. **An italic first line:** `Last revised <date>.`, the code that produced it, the results files its numbers
   come from, and its status if preliminary (what blocks the rest, with a link).
3. **A short framing paragraph** only if the reader needs it to follow the questions (what can and can't be
   answered yet, and why).
4. **A numbered list of the questions the report answers.**
5. **Summary:** bullets, each tagged with the number of the question it answers, e.g. `**(2) Short claim.**`
   Definitions the whole report rests on come first. Then the key figure.
6. **Results:** figures and results together, uninterrupted. Each figure gets a caption saying what a dot, a
   line and a band are, and whether a drawn fit is the model or only a guide for the eye.
7. **Methodology** (optional): when the method is part of what the reader must judge, give it its own section
   after the results. Otherwise put it in the appendix.
8. **Caveats:** what limits the conclusions (small groups, confounds, assumptions they rest on).
9. **Questions** for the collaborator or experimenter: numbered, each self-contained, with the session or item
   it is about and what answer would change.
10. **Appendix:** assumptions made to run the analysis, the reasoning behind rules and thresholds (e.g.
    false-alarm rates), model formulas, what is left out and why, data problems found.

## Writing

- **Plain terms for the collaborator.** Define jargon at first use; give numbers with units and a sense of
  scale (e.g. "+19% of baseline diameter", "4–6 animals per group").
- **Current state only.** No revision history, "update" notes or "previously we said" in the body.
- **Frame questions as the report's, not a person's.** Name a person where a method, definition or data layout
  is theirs ("Mike's 6 µm cut-off"), not as the owner of a question.
- **Quote numbers from the generated results files** (the ones the first line cites); never retype or
  recompute them by hand in the report. If a number changes, rerun the code, then update the text.
- **Say what a null means.** With few animals, "not established" or "untested", plus the size of effect that
  could have been detected, rather than "no effect".
- **Use they/them, or write around it,** for anyone whose pronouns you don't know.

## Analysis habits the reports rely on

- **The statistical unit is the independent one.** Cells, vessels, trials or stacks are nested in animals (and
  sessions in animals): use mixed models or per-animal summaries, and never count nested items as independent
  animals. Say in Caveats where the nesting is only approximated (e.g. sessions treated as separate animals).
- **Judge small effects against controls at matched time points,** not against zero, when they are about as
  large as control drift.
- **Prefer observed reference events to derived ones** (a sensor crossing a threshold over a computed midpoint),
  and say how each is defined.
- **Never reassign a session or group by its response.** Group membership comes from metadata or records; a
  weak responder stays in its group, flagged as a question.
- **Record every decision made without the data owner** (group assignment, exclusion, threshold) as "the
  user's call, <date>, pending an answer": in the project's `AGENTS.md`, in the report's appendix as an
  assumption, and as a question until answered. Record the source of each exclusion too (who advised it).
- **Fix feature definitions once.** When features (onset, peak, recovery...) need choosing, compare candidate
  definitions once, write the choice and its evidence into a definitions supplement, and have every later
  analysis call the same code and cite that supplement instead of redoing the comparison.
