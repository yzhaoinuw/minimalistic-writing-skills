# The background doc

A report-oriented analysis repo has one plain-terms background doc beside the reports, `background.md` at the
repo root. It is written for the analyst, to get up to speed on the experiment and the science, and to explain
the project to others.

## What goes in it

- **The project in a minute or two:** the experiment, the question, and what the analysis does, in one breath.
- **The science and the methods** the reports assume: the biology, the preparation, the instruments, the design
  and the statistics, at textbook level, not a literature review.
- **A worked example** when the setup is hard to picture (one session, start to finish).
- **Words that mean different things here:** overloaded terms and what each means in this project.

## How it is written

- **Same writing rules as the reports** ([writing.md](writing.md)): plain terms, the point first, the reasoning
  laid out.
- **Mark where facts come from.** Facts about the experiment say whether they come from the data or from the
  experimenter; anything unconfirmed is marked so, and its open question goes in the data overview.
- **No results, and not the data as recorded.** Numbers and findings stay in `reports/`, and checks of the data
  against this description go in the data overview ([data_overview_report.md](data_overview_report.md)). The
  background doc links to them, and reports link to it instead of re-explaining the background.
- **Separate from `project_overview.md`**, which covers code and data layout. Point to it from `AGENTS.md` and
  `README.md`.
- **One section per topic.** Add a topic as a new short section in the same style.
