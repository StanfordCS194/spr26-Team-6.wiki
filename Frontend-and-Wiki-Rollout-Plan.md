# Frontend and wiki rollout plan

This page defines **mandatory wiki updates** that accompany each frontend code milestone ([GitHub Issues #13–#15](https://github.com/StanfordCS194/spr26-Team-6/issues)). The detailed technical spec lives in the repository:

**[docs/FRONTEND_IMPLEMENTATION_PLAN.md](https://github.com/StanfordCS194/spr26-Team-6/blob/main/docs/FRONTEND_IMPLEMENTATION_PLAN.md)** (canonical architecture and component breakdown).

---

## Rule

Any PR that implements behavior for **#13**, **#14**, or **#15** must either:

1. Include the wiki edits listed for that issue in the **same merge window** (paired commit to `spr26-Team-6.wiki`), or  
2. Open a wiki PR immediately labeled **blocked-by-wiki** until the checklist is complete.

Do not merge substantial UI without updating documentation—reviewers should block on this.

---

## Issue #13 — Sidebar

**Code (summary):** Next.js app shell, scrollable RFP list, `RfpCard`, global header with search + profile entrypoint, selection contract (URL or shared state).

### Wiki checklist (copy into PR description)

- [ ] [System Architecture](System-Architecture): Confirm the **Next.js UI** subsection (sidebar, filters, header) still matches what shipped; adjust prose or the mermaid **ui** subgraph if layout ratios or region names changed.
- [ ] This page: Mark **#13** complete in the status table below.
- [ ] If list data source changes (e.g. from mock to API): add one sentence under System Architecture **Design notes** about how the **score cache** feeds the sidebar.

---

## Issue #14 — Detail Window

**Code (summary):** Empty vs detail states, action bar (save, summary, optional draft proposal), SOW viewer, AI analysis tab.

### Wiki checklist

- [ ] [System Architecture](System-Architecture): If the **summary / RAG** trigger path or sequence changed vs the “Amendment and summary flow” diagram, update that section or add a short “UI-triggered summary” subsection.
- [ ] This page: Mark **#14** complete in the status table; note **stub vs live RAG** in one line.
- [ ] Optional: When user-visible prototype is stable, add a sentence to [Customer Discovery Summary](Customer-Discovery-Summary) under prototype / instrumentation context (links to demo).

---

## Issue #15 — Profile

**Code (summary):** Profile drawer or page, capability fields, past experience, saved RFPs grid, optional URL ingest stretch.

### Wiki checklist

- [ ] [System Architecture](System-Architecture): If `CONTRACTOR`, `SAVED_PROJECT`, or `PAST_PERFORMANCE` fields diverge from the ER diagram, update the **Core data model** section (diagram or bullets).
- [ ] This page: Mark **#15** complete; if stretch ingest ships, add a bullet under Design notes or here under **Stretch (documented)**.
- [ ] [Product Requirements Document (PRD)](Product-Requirements-Document-(PRD)): Add a comment in the Google Doc or a wiki note pointing from shipped fields to PRD section IDs (keep wiki page as pointer only).

---

## Rollout status

| Issue | Title | Wiki checklists done (date / PR) |
|-------|-------|-----------------------------------|
| #13 | Sidebar | _Pending_ |
| #14 | Detail Window | _Pending_ |
| #15 | Profile | _Pending_ |

_Update this table when each issue’s wiki tasks are merged._

---

## Related pages

- [System Architecture](System-Architecture) — end-to-end and UI architecture  
- [Product Requirements Document (PRD)](Product-Requirements-Document-(PRD)) — link to Google Doc  
- [Customer Discovery Summary](Customer-Discovery-Summary) — qualitative / quantitative follow-ups and instrumentation TODOs
