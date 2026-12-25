# AGENTS.md — instructions for AI agents maintaining this repository

This repository is AI-native: it is written for human readers and maintained
by AI agents working for its owner, Paul. If you are an agent, read this file
first.

## Read order

1. **AGENTS.md** (this file) — the rules.
2. **STATE.md** — where things stand right now.
3. **index.json** — the canonical inventory of every series, article, and
   skill. If it is not in index.json, it does not officially exist yet.

## What this repository is

Paul writes about AI philosophy, what he has personally tried, and practical
tips a reader can use. Assume a curious person with work of their own and
no interest in learning software development. Technical references are optional.

## Choose one home for each article

AI Philosophy is the main focus. Classify by what the reader takes away.
Personal experience is welcome in all three categories.

- **AI Philosophy** (`ai-philosophy/`) gives Paul room to make an argument,
  share a hot take or pursue a question. Start from his actual position.
  Distinguish what happened from what he thinks it means. Preserve a sharp
  claim when supported. Never manufacture controversy or settle an open
  question on his behalf. AP-05 belongs here even though it names Orca.
- **The Basics** (`basics/`) explains a general term or answers a question.
  Use an everyday example and link to a deeper resource when useful.
- **Pro Tips** (`pro-tips/`) helps a reader accomplish something. Prefer a
  specific tool and a real use case, such as checking an update in Muse
  Spaces. Say what to try and how to check the result. Distinguish personal
  experience from current product instructions. Verify changeable details
  before giving them. Use a task label for tips that work across tools.

Link across categories when a topic overlaps. Avoid copying the same article.
A supporting page, course resource or term list is not a fourth category.

## Editorial judgment

- Read the author's source before drafting. Preserve the observation, decision,
  reason and consequence where recorded. A remembered preference, an inference
  and a recommendation are different things. Mark examples as examples.
- Notice how Paul thinks in *Forming a Reading Culture*, *God with Us* and
  *Planted*. He notices an ordinary detail, follows a question and makes
  room for a deeper idea. Sometimes the question remains open. Keep his
  curiosity and specificity. Leave unrelated theology and imagery alone.
- A personal essay, a short tip and a story about a mistake can take different
  shapes. Write in the first person when the experience is Paul's. Never
  invent dialogue, feelings, biographical details, results or motives. Ask
  about a consequential gap or leave it out. Preserve uncertainty.
- Use a precise term when it helps the reader see something. Explain it in
  context. Link out for setup, commands and platform details. A reader should
  be able to take the idea with them if the product disappears.
- Before publishing, read the prose aloud. Cut stock openings, labeled bullet
  narratives, repeated slogans and conclusions that retell the entire piece.
  Compare neighboring essays for repeated structure. A pattern needs evidence
  and can be provisional. An article may have an empty patterns or terms list.

## Scope — what belongs here, and what stays out

This repository records the AI journey, and only what other people can
reuse (set by Paul, 2026-10-30):

- **Belongs here:** the journey's story at the level of method; general
  rules and patterns; skills meant to be shared.
- **Stays out:** personal information, and the specifics of any particular
  project — its names, people, dates, decisions, and data. A project may
  appear only as a generic example of a method ("a ministry project," "an
  online store"), never as a record of the project itself.
- Project specifics live in their own homes — their repositories and
  trackers. When a lesson seems to depend on a project detail, generalize
  the detail until the lesson stands without it. If it cannot, the
  material belongs somewhere else.
- When in doubt, leave it out. A generality can be added later; an
  over-specific commit lives in the history forever.

## Rules

- **English** for filenames, headings, and canonical terms. Preserve
  source-language quotations when fidelity requires it.
- **Privacy line:** write every article as if it were already public. Never
  include exact residence, family identities, or pastoral/people data.
- **Use a separate sequence for each category.** AI Philosophy uses AP-01,
  The Basics TB-01 and Pro Tips PT-01. Keep published IDs stable. Cross-category
  references use the full ID. Use a numeric entry in front matter and number
  in index.json. Display at least two digits in filenames and headings.
  Preserve the unnumbered title field. Legacy numbers are historical only.
- **Check EDITORIAL-ROADMAP.md and index.json before assigning an ID.**
  Planned IDs are reserved. On publication move the record to articles or
  basics, update the roadmap and category indexes, and link the live text.
  Backlog ideas receive IDs only when scheduled.
- **Front matter is required** in every article (see
  templates/article-template.md). Keep it accurate when an article changes.
- **Link, don't re-explain.** When an article needs a concept that has
  a basics article, link to it. The glossary gives the two-line version
  and links to basics for the full treatment.
- **index.json is canonical.** Any commit that adds, moves, renames, or
  changes an article, category, or skill updates index.json in the same commit.
  Keep the root and category README links in sync with the catalog.
  Schema v3 stores id, category, number and path for every published piece.
  Philosophy and Pro Tips have a summary. Pro Tips also have a tool or task
  label. Preserve legacy_paths and legacy_number when present. Old paths
  are bookmark links, excluded from article counts.
- **STATE.md is updated at the end of every working session**, in the same
  commit as the work it describes when practical.
- **One article (or one fix) per commit.** Commit messages say what changed
  and cite the article number when one is touched.
- **The owner approves changes.** Direct commits and pushes to `main` need
  Paul's explicit go-ahead. Never commit secrets or personal information.
  Pull requests follow the merge policy below — its one scoped exception.

## Pull requests and merging (owner-granted experiment, 2026-10-30)

- Agents working in this repository may open pull requests for proposed
  changes.
- The maintaining agent may **merge** pull requests in **this repository
  only**, after the consistency checks above pass and the pull request
  description states what changed and why. Paul granted this on
  2026-10-30 as an experiment in agent-managed maintenance.
- The permission is scoped to `ai-playbook`. It does **not** extend to any
  other repository, where the owner's per-change review and explicit
  merge instruction remain required.
- Paul may revoke it at any time; a revocation is recorded here and in
  STATE.md.
- **Minimum viable complexity.** Do not add folders, files, or process that
  the current content has not earned.

## Consistency checks — run before calling work done

1. index.json matches the files on disk (paths, titles, statuses).
2. Every internal link resolves to a real file.
3. Check front matter, both indexes and the destination of every legacy link.
4. Every term an article lists in its front matter exists in glossary.md.
5. Declared patterns link back to the article in patterns.md and vice versa.
6. STATE.md reflects the new state of the repository.
7. Resource entries in resources/README.md and index.json agree.

## Where things live

| Thing | Place |
| --- | --- |
| AI Philosophy | `ai-philosophy/NN-slug.md` |
| Pro Tips | `pro-tips/NN-slug.md` |
| Roadmap | `EDITORIAL-ROADMAP.md` |
| Old bookmarks | Paths listed in `legacy_paths` (links only) |
| Skills | `skills/<skill-name>/` (SKILL.md + README.md) |
| Templates | `templates/` |
| Principles | `patterns.md` |
| The Basics | `basics/NN-slug.md` |
| Resource library | `resources/` |
| Learning path | `learning-path.md` |
| Terms | `glossary.md` |
