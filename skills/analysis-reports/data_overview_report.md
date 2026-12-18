# The data overview

The first report in `reports/`, named `data_overview.md`: what the data holds, whether it matches what the
collaborator told us about it, and what it looks like. It is written before the reports that answer the
collaborator's questions, and they link to it instead of restating the data. It complements the background doc,
which covers the science and the experiment as designed but holds no numbers.

## What goes in it

The same layout as any report ([report_template.md](report_template.md)), answering:

1. **Does the data match what we were told?** Counts at each level (animals, sessions, items), groups, channels
   and timings, checked against the collaborator's description and the background doc. Each mismatch says what
   we were told, what the data shows, and how the analysis handles it.
2. **What does the data look like?** Plots of the raw data. Plot every animal or session when that is
   reasonable; when there are too many, plot one example per type (group, condition, kind of recording) and say
   how the examples were picked, or ask the user which to show.
3. **What problems did we find, and how are they handled?** Quirks and bugs: corrupted stretches, jumps,
   missing channels, mislabeled files. Each says where it is and what was done (excluded, fixed, kept).

Facts confirmed from the data (an assignment, what a variable holds) and one-off answers to the collaborator's
questions about the data go here too; an answer to a direct question also goes back to whoever asked. Open facts
about the data set are numbered under Questions, each one's only copy.

## What stays out

- **Comparisons between groups and answers to the collaborator's questions.** They go in the report that owns
  the question. The overview describes the data; it doesn't compare.
- **The science and the experiment as designed:** the background doc.

Other reports list only the data problems that change their own numbers, and link here for the details.
