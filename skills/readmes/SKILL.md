---
name: readmes
description: Conventions for a README or other doc that tells people how to install, set up or use a project (a setup guide, a usage guide). Use when writing, revising or trimming such a doc. Not for analysis write-ups to a collaborator; those are analysis-reports.
---

# READMEs

Rules for the docs that tell people how to install, set up and use a project: the README, and setup or usage
guides. Project-specific facts live in the project's `AGENTS.md`; where they disagree, the project's `AGENTS.md`
wins.

## The guiding principle

Write for someone deciding whether to bother, who will stop reading. They want to know what the project does,
whether it fits them, and the shortest path to using it. Tell them what to do; leave out what only shows that the
work was done. Every rule below serves this principle; when a rule and the principle clash, follow the principle.

## Structure

- **What it is, first:** one or two sentences on what it does and who it is for. Then, when the doc has more than
  a few sections, a contents list, so the reader sees the map before the prose.
- **Order by what the reader does,** not by topic: install, first use, everyday use, then the rest. Optional and
  advanced setup (auto-update, extra models, other platforms) goes after the main path, in its own section, not
  inside Install.
- **Troubleshooting entries start from what the user sees** (the error, the symptom), then the fix.

## What to say

- **Say what the user does.** Explain how something works only where it changes what they do: they need to know
  that updates are checked and what to do when one fails, not how often or how versions are compared.
- **Cut what the previous line already implies,** including a preamble that describes the table, video or code
  block right below it.
- **Tables or lists, not paragraphs,** for choices, options, fields and platforms.
- **Current state only.** No "new in v2", "now supports" or "previously".

## Keep it true

- **Check every claim about behavior that you touch against the code,** and fix or delete what is wrong. Long docs
  hide stale claims: nobody rereads the parts they skim.
- **When trimming, keep every step a user acts on.** A trim that drops one is a bug, however much shorter it reads.
