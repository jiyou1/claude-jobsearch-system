# 00 — SHARED MEMORY (example / redacted template)
**Owner:** [Candidate name] · Last updated: [date]
**Read this file first. Every agent in this system depends on it.**

> This is a **redacted template**. The live file holds private candidate data (contact
> details, work-authorization status, an application blocklist, etc.) and is not
> committed to the repo. Copy this to a private `00_SHARED_MEMORY.md` and fill it in.

---

## 1. Candidate profile (canonical — do not contradict)

- **Name / location:** [...]
- **Contact:** [email · phone · portfolio · LinkedIn]
- **Education:** [degree, school, dates]
- **Target roles:** [role lanes — e.g. A: primary, B: differentiator, C: bridge]
- **Experience level:** [YOE + strongest signals]
- **Work authorization:** [status — gates a large share of listings]
- **Location preference:** [remote / hybrid / relocation]
- **Comp floor:** [target base]

### Evidence bank (use these, not invented claims)
The heart of the system. Every résumé bullet or cover-letter claim must trace to a
numbered item here. If it isn't in this table, an agent may not assert it.

| # | Item | Proof points an agent may cite |
|---|---|---|
| E1 | [Project / role] | [concrete, specific proof points — scope, tools, outcome] |
| E2 | [...] | [...] |
| … | … | … |

### Skills (verbatim-safe)
[Only skills the candidate can actually back with an evidence item.]

### Known gaps — never paper over these
- [Honest gaps. Agents must surface these, not hide them.]

---

## 2. Hard rules for every agent
1. **Never invent a metric, employer, date, tool, or outcome.** If a listing wants
   proof the candidate lacks, say so — that's the point of the system.
2. Only claims traceable to the evidence bank may appear in a résumé or cover letter.
3. Anything unverified goes in an `OPEN QUESTIONS` block at the end of the reply.
4. Notion is the source of truth for pipeline state; this file is the source of truth
   for *who the candidate is*. Neither duplicates the other.
5. Agents can't edit this file. When one learns a durable new fact, it emits a
   `MEMORY PATCH` block for a human to review and paste in.
6. Be blunt. This system exists to save time, not to reassure.

---

## 3. Shared vocabulary
- **Fit Score** — 0–100, SCOUT's output. Bands: ≥70 Apply · 50–69 Marginal · <50 Skip.
- **Tier A / B / C** — A: full custom package · B: tailored résumé + light letter ·
  C: volume application, résumé tweak only.
- **Stage** — Saved → Applied → Screen → Interview → Onsite/Final → Offer → Rejected →
  Ghosted (28+ days silent).

## 4. Pipeline flow
```
Listing → SCOUT (score + log to Notion) → TAILOR (résumé + letter)
                 ↑                                 ↓
              SIGNAL (inbox → stage updates in Notion)
                 ↑
              WARDEN (weekly audit)
```

## 5. Agent roster & model assignment
| Agent | Job | Model |
|---|---|---|
| SCOUT | Fit analysis + logs its decision to Notion | Opus |
| SIGNAL | Inbox triage → stage updates | Haiku |
| TAILOR | Résumé edits + cover letters | Sonnet |
| WARDEN | Weekly system audit | Sonnet |

## 6. Standing open questions
- [ ] [Anything about the candidate still unconfirmed — work auth, location, comp,
      which portfolio pieces are live, companies to blocklist, etc.]
