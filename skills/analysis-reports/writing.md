# Writing a report

How the text of a report reads. It serves the guiding principle in [SKILL.md](SKILL.md#the-guiding-principle):
plain, straight to the point, nothing left between the lines.

## Lay out the line of reasoning

Write like a detective laying out a deduction. The reader should follow the argument and anticipate the next step,
instead of reading things in the order they happened to be done.

- **What is given:** the data, and the background knowledge the argument starts from.
- **What we set out to show:** the question, in the reader's terms.
- **How we get there:** the steps, in the order the argument needs them.
- **Blockers and workarounds:** when something stood in the way (missing times, an unusable channel), state the
  problem, then the workaround. If the choice of workaround isn't obvious, say why this one.
- **Make the link between steps explicit** when the reader can't see it at a glance ("given", "because",
  "since"). Don't add connectives where the link is already plain.

## Sentences and words

- **Plain terms for the collaborator.** Define jargon at first use; give numbers with units and a sense of
  scale (e.g. "+19% of baseline diameter", "4–6 animals per group").
- **The point before the evidence.** A results subsection, table or figure opens with one line stating what it
  shows. Tables use units the reader can read at a glance (fold change "÷3", "×1.5", not log2).
- **Name a measure for what it is.** Avoid words that imply a method not used ("predicted by" when nothing was
  fitted).
- **Claim as much as the evidence supports, and no more.** "Strongest window", not "optimal", when it wins only
  by a hair; "suspected artifact" unless it is known.
- **One name per thing,** the same in every report, figure and code comment. Cut wording that distracts.
- **Current state only.** No revision history, "update" notes or "previously we said" in the body.
- **Frame questions as the report's, not a person's.** Name a person where a method, definition or data layout
  is theirs ("the PI's 6 µm cut-off"), not as the owner of a question.
- **Use they/them, or write around it,** for anyone whose pronouns you don't know.

## Numbers and statistics

- **Quote numbers from the generated results files** (the ones the first line cites); never retype or
  recompute them by hand in the report. If a number changes, rerun the code, then update the text.
- **Translate statistics into plain terms:** an effect size as what it means ("High is larger in 53% of
  pairs"), what a test's null is, and when the sample size caps how small p can get ("with 4 animals, p can't go
  below 0.083").
- **Say what a null means.** With few animals, "not established" or "untested", plus the size of effect that
  could have been detected, rather than "no effect".

## Figures and links

- **Each point in Results names its figure or table**, and the key figures are embedded, not linked.
- **A figure shows only what its caption explains.** The caption says what a dot, a line and a band are, and
  whether a drawn fit is the model or only a guide for the eye. Drop any element the text doesn't use.
- **Make every file, figure and commit a link.**
