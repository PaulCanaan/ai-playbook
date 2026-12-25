# STATE — where things stand

*For agents: read this after AGENTS.md. Update it at the end of every
working session, in the same commit as the work it describes when
practical.*

## Current state (2026-12-25)

- Repository created by Paul on 2026-10-30 and seeded the same day with the
  v3 structure he approved: frame (AGENTS.md, README.md, index.json,
  templates), Article 001, glossary, patterns, and the skills shelf.
- **Series 1 — The Personal Agent:** Article 001 published (Living).
  Article 007 (Onboarding Someone Else) published out of order on
  2026-11-03 — a second person onboarded, written the week it
  happened. Article 002 (Giving the Agent a Memory It Can Keep)
  published 2026-12-22 at Paul's go-ahead. Articles 003–006 remain
  planned (titles in index.json).
- **Series 2–4:** named and described in index.json and the README.
  Series 2 has five articles: Article 008 (From Records to
  Workboards), published 2026-11-17, Article 009 (The Overview That
  Maintains Itself), published 2026-11-24, Article 010 (Planning
  Events, Learning Preferences), published 2026-11-24, Article
  011 (How We Build an App on Muse Spaces), published 2026-11-24, and
  Article 012 (How to Use a Dot as Your Chief of Staff), added 2026-12-16.
  Four outlines remain, with no ready drafts. Series 3 and 4 have no articles published
  yet.
- **Skills:** none published. skills/README.md explains the shelf and the
  publishing rule.
- **Basics:** the concept layer is live — basics/ holds fourteen articles
  in two tracks (concepts: LLM, token, context window, CLI, API, MCP,
  agent loop, RAG, embedding, AI infrastructure, inference; tools: GitHub, Obsidian, IDE)
  plus an index; the glossary and learning path link to them. The planned
  basics queue is now empty.
- **Knowledge base:** resources/README.md holds the curated library (10
  resources — six seeded by Paul, four added by his agent) and
  learning-path.md arranges them into Stages 0–4 for future readers.
- The repository is public; keep all examples generalized and public-safe.
- **Maintenance experiment (2026-10-30):** agents may merge pull requests
  in this repository — see the merge policy in AGENTS.md.

## Next candidates

- The planned basics queue is empty. The 009–011 Series 2 set queued 2026-11-24 has now shipped, so the
  weekly queue holds no journey article with source material on record. The weekly working session
  for this repository is live (Tuesdays, approved by Paul on 2026-10-30);
  its runs have shipped What is an embedding?, What is AI infrastructure?,
  What is inference?, What is an IDE?, and Article 008.
- Articles 003–006 in outline (see the design record in index.json's
  planned list).
- The 2026-11-21 skills batch (twenty-one compact stories, one per skill
  the owner and agent built together) is queued in the story log, but it
  has no series, article numbers, or order on record yet — shipping it
  needs Paul's call on placement.

## Session log

- **2026-12-25** — Revised the editorial guidance and template before the
  article pass. Added question-led navigation and a no-code dinner exercise.
  Technical study is optional. Article numbers, dates and paths stay stable.

- **2026-12-25** — [Editorial audit](EDITORIAL-AUDIT.md) of all 35 files at
  01fec63. Paul wants to prioritize AI philosophy, first-person experience
  and practical tips, with technical concepts available as needed. The audit
  proposes revisions. Published articles and the inventory are unchanged.

- **2026-12-22** — Article 002, Giving the Agent a Memory It Can Keep
  (Series 1), written from the Personal Context OS story on record and
  published at Paul's go-ahead; wired into the glossary (durable
  context, context pack), patterns (1, 2 and 5 now also proved by
  Article 002), the README, and index.json (moved from
  planned_articles to articles). Articles 003–006 remain planned.

- **2026-12-16** — Added Article 012 to Series 2: practical use of Dots for
  reviewable project work, scheduled checks, and human approval boundaries.
  Updated the canonical index, README, and pattern evidence in the same change.

- **2026-10-30** — Repository designed (v3: human-friendly + AI-native)
  and seeded. Frame, Article 001, glossary (12 terms), patterns (6),
  skills shelf, and this file committed at Paul's direction.
- **2026-10-30** — Paul granted agents PR-merging permission for this
  repository only (an experiment). First exercise: the pull request that
  recorded the policy in AGENTS.md, opened and merged by the agent.
- **2026-10-30** — Paul set the content boundary: journey record, general
  rules, and shareable skills only — no personal information, no project
  specifics. Recorded as the Scope section in AGENTS.md (PR #2).
- **2026-10-30** — Basics batch 2 written at Paul's direction: context
  window, RAG, and agent loop complete the planned concept set, wired
  into the glossary, basics index, and learning path (Stages 1, 2, 4);
  embedding and an infrastructure cluster (AI infrastructure, inference)
  queued as the next planned basics (PR #6).
- **2026-10-30** — Basics gained a tools track at Paul's direction:
  What is GitHub? and What is Obsidian?, wired into the glossary,
  learning path (Stages 1 and 4), and index (PR #5).
- **2026-10-30** — Basics batch 1 written at Paul's direction: five
  concept articles (LLM, token, CLI, API, MCP) in a new basics/ layer,
  with a basics template, glossary entries, and links wired from the
  learning path and front door (PR #4).
- **2026-10-30** — Knowledge base added at Paul's direction: the resources
  library (his six repositories plus four agent-chosen additions, each
  verified live and annotated) and a five-stage learning path for future
  users (PR #3).

- **2026-10-30** — Weekly working session, first run: What is an
  embedding? written (basics, Stage 4, concepts track), wired into the
  glossary, basics index, and learning path (Stage 4); the RAG article's
  \"Planned\" note for embedding updated to a live link; index.json moved
  embedding from planned_basics to basics; the stale \"weekly cadence
  awaits go-ahead\" line corrected to record Paul's 2026-10-30 approval
  and the live Tuesday session.

- **2026-10-30** — Weekly working session: What is AI infrastructure?
  written (basics, Stage 4, concepts track), wired into the glossary,
  basics index, and learning path (Stage 4); index.json moved AI
  infrastructure from planned_basics to basics; inference remains as
  the last planned basic.

- **2026-11-03** — Article 007, Onboarding Someone Else (Series 1),
  written at Paul's direction from the week's real work: helping a
  second person start a Personal Context OS, onboard their own
  personal agent, set up a coding agent, and record a first skill
  (a sermon-clip workflow). Published out of order — Articles
  002–006 remain planned — and the queue is unchanged: inference
  is still the last planned basic. Glossary gained Coding agent;
  Patterns 1, 4, and 5 are now also proved by Article 007.
- **2026-11-03** — What is an IDE? queued as a planned basic (tools
  track) at Paul's direction, behind inference in planned_basics.
  Nothing written yet; the weekly session ships it after inference.
- **2026-11-06** — Article 008, From Records to Workboards (Series 2),
  queued as a planned article at Paul's direction, behind inference
  and What is an IDE? in the weekly queue. Queue-only change: no
  article written, nothing else moved.
- **2026-11-10** — Weekly working session: What is inference?
  written (basics, Stage 4, concepts track), wired into the
  glossary, basics index, and learning path (Stage 4); the AI
  infrastructure article's \"Planned\" note for inference updated to
  a live link; index.json moved inference from planned_basics to
  basics; What is an IDE? remains as the last planned basic.
- **2026-11-17** — Weekly working session: What is an IDE?
  written (basics, Stage 3, tools track), wired into the
  glossary, basics index, and learning path (Stage 3); index.json moved
  IDE from planned_basics to basics; the planned basics queue is now
  empty — the next weekly item is Article 008, From Records to
  Workboards.

- **2026-11-17** — Weekly working session (catch-up run): Article 008,
  From Records to Workboards (Series 2), written from the story on
  record in the 2026-11-06 story log — the first Series 2 article;
  wired into the glossary (workboard, dashboard, kanban), patterns
  (1 and 5 now also proved by Article 008), the README, and index.json
  (moved from planned_articles to articles). The planned basics queue
  stays empty; Articles 002–006 remain planned, and the two
  2026-11-13 stories remain proposed next Series 2 articles, pending
  addition to index.json.

- **2026-11-24** — Weekly working session (queue step): Articles 009–011
  queued as planned Series 2 articles (PR #11 pattern — index.json,
  README.md, STATE.md only; no article written yet). The Overview That
  Maintains Itself, Planning Events, Learning Preferences, and How We
  Build an App on Muse Spaces, in that order, from the story-log entries
  of 2026-11-13 and 2026-11-20.

- **2026-11-24** — Weekly working session: Article 009, The Overview That Maintains Itself
  (Series 2), written from the story on record in the story log;
  wired into the glossary (space, refresh rhythm, rolling window), patterns
  (1, 5 and 6 now also proved by Article 009), the README,
  and index.json (moved from planned_articles to articles).

- **2026-11-24** — Weekly working session: Article 010, Planning Events, Learning Preferences
  (Series 2), written from the story on record in the story log;
  wired into the glossary (debrief, standing rule, boundary), patterns
  (1, 4 and 5 now also proved by Article 010), the README,
  and index.json (moved from planned_articles to articles).

- **2026-11-24** — Weekly working session: Article 011, How We Build an App on Muse Spaces
  (Series 2), written from the story on record in the story log;
  wired into the glossary (read back, silent failure, operations loop), patterns
  (1, 5 and 6 now also proved by Article 011), the README,
  and index.json (moved from planned_articles to articles).
