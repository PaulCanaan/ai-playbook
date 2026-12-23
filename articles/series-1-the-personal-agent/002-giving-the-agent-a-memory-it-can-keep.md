---
entry: 2
title: "Giving the Agent a Memory It Can Keep"
series: 1
series_title: "The Personal Agent"
date: 2026-12-22
status: Living
patterns: [1, 2, 5]
terms: [personal-context-os, durable-context, context-pack, markdown]
---

# Article 002 — Giving the Agent a Memory It Can Keep

## The story

- **The problem was not intelligence. It was amnesia.** In the first weeks
  with a personal agent, every conversation started near zero. Who I am, how
  I like to work, what my projects are, what must never happen without
  asking — re-explained, re-guessed, re-corrected. An agent that restarts
  from zero does not stay neutral; it fills the gaps with plausible guesses,
  and plausible guesses about a person's life are wrong in expensive ways.
- **So I gave it a memory I own.** In mid-October 2026 I built what I call
  the **Personal Context OS**: a private repository of curated
  [Markdown](../../glossary.md) files — identity, preferences, domains,
  projects. Plain text, in a [repository](../../glossary.md) with history,
  under my control. Any assistant can load it; no platform owns it. If I
  change agents tomorrow, the memory comes with me.
- **Curated is the load-bearing word.** This is not a dump of everything.
  It holds durable, high-level context: the things that stay true across
  months. It deliberately leaves out exact residence, family identities,
  and private people-data. And it leaves out project detail — status,
  tasks, evidence — which lives in a separate tracking layer (that
  separation is Article 003). A memory that tries to hold everything loads
  badly and rots quickly.
- **It grew by interview, not by surveillance.** The layers were filled in
  short rounds — about me, how I work, my life, my projects — where the
  agent asked, I answered, and the answers were written down and approved
  before they were committed. When a layer was missing (devices, daily
  life), we noticed the gap, drafted it in the same style, and added it.
  The owner approves what the memory says; the agent does not quietly
  decide who you are.
- **Then I almost ruined it with maintenance.** A few weeks in, an audit
  proposed a twelve-part write-back scheme to keep every detail current.
  I retired it the same day. The memory does not need to record every
  detail — that is the tracking layer's job. A context system that adds
  management burden has failed, however thorough it looks.
- **What changed.** The agent stopped re-asking settled questions. New work
  starts from my actual preferences and rules instead of generic defaults.
  Corrections stick: fix the file once, and every later conversation
  inherits the fix. The model did not get smarter. The memory got kept.

## In plain words

- **Personal Context OS** — my name for the durable context layer: a
  private repository of curated Markdown files — identity, preferences,
  domains, projects — that any assistant can load. "OS" because it works
  like an operating system for the agent: the stable layer everything else
  runs on.
- **Durable context** — the facts about a person that stay true across
  months: who they are, how they work, what they value, what their standing
  rules are. The opposite of today's status, which belongs in a tracker.
- **Context pack** — a small, named bundle of context files loaded together
  for one kind of work, so the agent loads what the job needs instead of
  the whole memory every time.
- **Markdown** — a way of writing formatted text with simple characters —
  `#` for headings, `-` for lists — in plain-text files any program can
  read. The memory is written in Markdown so it outlives any one app.

Every term also lives in the [glossary](../../glossary.md).

## How it works

The memory is a small set of layers, each answering one question:

```text
Personal Context OS — files you own, plain text, with history
│
├── Identity      — who I am, what I am building toward
├── Preferences   — how I work, how I communicate, my standing rules
├── Domains       — the areas of my life and work, at a high level
├── Projects      — brief introductions only; detail lives elsewhere
└── State         — the few current facts worth loading by default
```

Three rules keep it working:

1. **Durable only.** If a fact will be stale next week, it does not belong
   here. Status and tasks live in the tracking layer; the memory holds what
   the tracker cannot say about you.
2. **The owner approves the memory.** The agent may draft and propose, but
   what the files say about the person is the person's call. Memory written
   without approval is just confident guessing with a filing system.
3. **Load the minimum sufficient context.** Context packs bundle the layers
   a job needs. Loading everything every time is not thoroughness; it is
   noise the agent then has to think through.

## Try it yourself

The smallest version, in an afternoon:

1. **Start one plain-text file about yourself.** Who you are, what you are
   working on, how you like to work, what an assistant must never do
   without asking. Save it somewhere you own — a private repository is
   ideal, a folder you back up is fine.
2. **Split it only when it asks to be split.** Identity, preferences,
   projects: separate files when one file stops being scannable, not
   before. Structure should be earned by use.
3. **Interview yourself in short rounds.** Have the agent ask five
   questions at a time about one layer; answer honestly; approve the
   written version before it is saved. Short rounds beat one giant form.
4. **Write corrections into the file, not just the chat.** When the agent
   gets a settled fact wrong, fix the memory that day. A correction that
   lives only in a conversation will be re-learned at your expense.
5. **Refuse the maintenance scheme.** When keeping the memory current
   starts needing its own process, cut the memory back to the durable
   layer instead. If it adds management burden, it has failed.

## What it proved

Three patterns from [patterns.md](../../patterns.md):

- **Pattern 1 — Context is infrastructure you own.** The memory lives in
  plain-text files under the owner's control, portable across agents and
  models. The day the platform changes, the context does not evaporate.
- **Pattern 2 — Separate the layers.** Durable context and project detail
  are different kinds of truth with different shelf lives. Keeping them in
  different homes is what lets each stay current.
- **Pattern 5 — Minimum viable complexity.** The twelve-part write-back
  scheme was retired on sight. A memory system earns its keep by reducing
  re-explaining, not by creating a new thing to maintain.

---

*Next in this series: Article 003 — Separating Memory from Management
(planned).*
