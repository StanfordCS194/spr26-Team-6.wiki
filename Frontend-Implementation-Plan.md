# Frontend implementation plan (as-built)

**Canonical location:** this wiki page (engineering docs for the dashboard live in the wiki, not the code repo).

The **Next.js** client under [`web/`](https://github.com/StanfordCS194/spr26-Team-6/tree/main/web) implements GitHub Issues [#13](https://github.com/StanfordCS194/spr26-Team-6/issues/13), [#14](https://github.com/StanfordCS194/spr26-Team-6/issues/14), and [#15](https://github.com/StanfordCS194/spr26-Team-6/issues/15). Product requirements remain in the [PRD (Google Doc)](https://docs.google.com/document/d/1gPhUZhes5RaExsT8kO_iatGe0guwdGa-rwMv7tH2UgE/edit?usp=sharing).

A static HTML/CSS prototype still lives at the repo root (`index.html`, `script.js`, `styles.css`) for reference; **new work targets `web/` only.**

## Stack and commands

- **Next.js 16** App Router, **TypeScript**, **Tailwind CSS** v4, `@tailwindcss/typography`, `react-markdown`.
- Run: `cd web && npm install && npm run dev` — see [`web/README.md`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/README.md) in the repo.

## Routes and layout

| Route | Purpose |
| ----- | ------- |
| `/`   | Full-screen dashboard: header + **30% / 70%** split (sidebar / detail) from `lg` breakpoint; stacked on small screens. |

Entry: [`web/app/page.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/app/page.tsx) renders [`Dashboard.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/Dashboard.tsx) inside [`DashboardContext`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/context/DashboardContext.tsx) via [`web/app/providers.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/app/providers.tsx).

## State and persistence

- **Context:** [`DashboardContext.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/context/DashboardContext.tsx) — `selectedRfpId`, `searchQuery`, `savedRfpIds`, `profile` (`ContractorProfile`), `profileOpen`, `toast`.
- **Persistence:** `localStorage` key `bagea-dashboard-v1` stores `{ profile, savedRfpIds }` after client hydration.

## Data (mock)

- Types: [`web/lib/types.ts`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/lib/types.ts) — `Rfp`, `ContractorProfile`.
- Mock RFPs: [`web/lib/mockData.ts`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/lib/mockData.ts) — `MOCK_RFPS`; each row includes `sowMarkdown` and `aiAnalysisMarkdown` stubs until PDF ingestion and RAG exist.

## Issue mapping (as-built)

### #13 Sidebar

- **Components:** `GlobalHeader`, `RfpSidebar`, `RfpCard`, `ScoreRing`.
- **RFP card:** agency, title, up to four tags, due date, contract value, circular score ring.
- **Header:** title, global search (filters sidebar list), profile control (opens #15 drawer).
- **Files:** [`GlobalHeader.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/GlobalHeader.tsx), [`RfpSidebar.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/RfpSidebar.tsx), [`RfpCard.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/RfpCard.tsx), [`ScoreRing.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/ScoreRing.tsx).

### #14 Detail window

- **Empty state** when no RFP selected.
- **Tabs:** Overview (markdown SOW via `react-markdown`) and AI analysis (stub markdown).
- **Actions:** Save to profile (idempotent message if already saved), Generate summary (toast stub), Draft proposal (stretch toast stub).
- **File:** [`DetailPanel.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/DetailPanel.tsx).

### #15 Profile

- **Drawer:** overlay + right panel; **Escape** and backdrop click close; `aria-expanded` / `aria-controls` on profile toggle.
- **Forms:** industries, sub-industries, goals, past experience text.
- **Saved RFPs:** list built from `savedRfpIds` + `MOCK_RFPS`; click selects RFP and closes drawer.
- **File:** [`ProfileDrawer.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/ProfileDrawer.tsx).

## Future API stubs (not implemented)

| Endpoint | Method | Purpose |
| -------- | ------ | ------- |
| `/api/rfps` | GET | Replace `MOCK_RFPS` with normalized rows from Postgres. |
| `/api/rfps/[id]/summary` | POST | Body: contractor profile ref; response: LLM summary via RAG. |
| `/api/rfps/[id]/proposal-draft` | POST | Stretch: template proposal from past performance. |
| `/api/contractor` | GET/PATCH | Persist profile server-side; today uses `localStorage` only. |

## Paired wiki documentation

- [System Architecture](System-Architecture) — **As-built frontend** subsection.
- [Customer Discovery Summary](Customer-Discovery-Summary) — instrumentation bullet for `web/` controls.