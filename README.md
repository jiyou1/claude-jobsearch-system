# Multi-Agent Job-Search System

A small multi-agent system that runs a job search. Specialized LLM agents read one
shared evidence file, score roles, keep a live pipeline in Notion, triage an inbox,
and draft application materials — with hard guardrails against fabrication.

The point of this repo is the **architecture**, not lines of code: prompt-scoped role
separation, MCP tool integration, and guardrail design. Each agent is a scoped prompt
(a Markdown "brief"); the interesting engineering is in how they're bounded and how
they compose.

---

## Why it's built this way

A job search is a pipeline problem with one hard constraint: **nothing about the
candidate may be invented.** So the system separates two kinds of truth:

- **Who the candidate is** → one canonical `SHARED_MEMORY` file (a numbered *evidence
  bank*, E1…En). The source of truth for identity.
- **Where each application is** → a live Notion database. The source of truth for
  pipeline state.

No agent duplicates the other's truth, and every claim an agent makes must trace to a
specific evidence item or it doesn't get made.

---

## Architecture

Four agents + one shared-memory spec, each a narrow role:

| Agent | Job | Model | Why that model |
|---|---|---|---|
| **SHARED_MEMORY** | Canonical candidate facts + evidence bank + hard rules. Every agent reads it first. | — | It's data, not an agent |
| **SCOUT** | Scores a listing 0–100 against the evidence bank, assigns a tier, and writes/updates the record in Notion itself | Opus | The only genuinely hard judgment call |
| **SIGNAL** | Read-only inbox triage → classifies job email, cross-references Notion, flags discrepancies | Haiku | Bounded classification |
| **TAILOR** | Adapts the résumé + writes the cover letter, constrained to evidence items only | Sonnet | Writing quality matters |
| **WARDEN** | Weekly audit of the whole system: flow, data integrity, throughput, agent health | Sonnet | Cross-checking, not creating |

```
Listing → SCOUT (score + log to Notion) → TAILOR (résumé + letter)
                 ↑                                 ↓
              SIGNAL (inbox → stage updates in Notion)
                 ↑
              WARDEN (weekly audit)
```

Model assignment is deliberate: **Opus** for the one real judgment call (fit scoring),
**Haiku** for cheap high-volume extraction/classification (inbox triage), **Sonnet**
for the two writing/cross-checking roles. Scoping each agent to one job keeps prompts
short, testable, and cheap to run.

---

## MCP integration

The agents reach real tools through the Model Context Protocol:

- **Notion MCP** — SCOUT queries the database schema at runtime, then writes *typed*
  records programmatically (Status, Score, Tier, Applied/Deadline dates, Source). It
  matches on `Company + Role` to **update rather than duplicate**, and it will **never
  move a record's status backward** (a later `Interview` from SIGNAL beats a stale
  `Applied`).
- **Gmail MCP** — SIGNAL reads and classifies inbound job email. **Read-only by
  design**: it can never send, label, archive, or delete.

The system runs as a **hybrid**: the judgment-and-writing agents (SCOUT, TAILOR) are
interactive chats that need human input and full context; the recurring agents
(SIGNAL's inbox sweep, WARDEN's weekly audit) run as **scheduled tasks** whose prompts
are self-contained so they don't depend on chat memory.

---

## Guardrail design (the interesting part)

1. **Evidence-grounding.** An agent may only assert claims traceable to a numbered
   evidence item (E1…En). If a listing wants proof the candidate lacks, the agent must
   *say so* — surfacing the gap is the whole point, not papering over it.
2. **No invented facts.** Never fabricate a metric, employer, date, tool, or outcome.
3. **Source-of-truth separation.** Memory = *who*; Notion = *state*. Neither writes the
   other's domain.
4. **Stage-monotonicity.** A write can't regress a record's stage; the further-along
   status always wins, and conflicts are flagged.
5. **Least privilege.** The classification agent (SIGNAL) has no mutate permission on
   the inbox at all.
6. **Human-in-the-loop memory.** Agents can't edit the shared-memory file. When one
   learns a durable new fact, it emits a `MEMORY PATCH` block for a human to review and
   paste in — preventing silent drift of the candidate's source of truth.
7. **Explicit open questions.** Anything unverified is surfaced in an
   `OPEN QUESTIONS` block rather than guessed.

---

## Files

| File | What it is |
|---|---|
| `00_SHARED_MEMORY.example.md` | Redacted template of the candidate/evidence spec (the live file holds private data and is not committed) |
| `01_SCOUT.md` | Fit scoring + Notion logging — Opus |
| `03_SIGNAL.md` | Inbox triage → stage updates — Haiku |
| `04_TAILOR.md` | Résumé tailoring + cover letters — Sonnet |
| `05_WARDEN.md` | Weekly system audit — Sonnet |

*(A separate record-keeping agent, `LEDGER`, was merged into SCOUT — logging is a cheap
add-on right after scoring, so a standalone agent wasn't worth the overhead. Retiring it
is itself a design decision: fewer agents, less to keep in sync.)*

---

## Running it

1. Fill in a private `00_SHARED_MEMORY.md` from the example template — candidate facts
   and the numbered evidence bank.
2. Create a Notion database for the pipeline; connect the Notion + Gmail MCP servers.
3. Run SCOUT and TAILOR as chats; run SIGNAL and WARDEN as scheduled tasks.

Placeholders like `<YOUR_NOTION_DATABASE_ID>` in the briefs are filled from your own
workspace.

---

Built by Jiyou "Ivy" Lee — product/UX designer who builds front-end (React/TypeScript).
The system started as a way to save time on my own search and became an exercise in
scoping how AI does useful, *bounded* work.
