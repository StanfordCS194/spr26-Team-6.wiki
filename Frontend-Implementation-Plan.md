# Frontend implementation plan (as-built)

**Canonical location:** this wiki page. The repo keeps code and a short runbook in [`web/README.md`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/README.md).

**Last synced with code:** June 2026.

The **Next.js** client under [`web/`](https://github.com/StanfordCS194/spr26-Team-6/tree/main/web) implements GitHub Issues [#13](https://github.com/StanfordCS194/spr26-Team-6/issues/13), [#14](https://github.com/StanfordCS194/spr26-Team-6/issues/14), and [#15](https://github.com/StanfordCS194/spr26-Team-6/issues/15). Product requirements remain in the [PRD (Google Doc)](https://docs.google.com/document/d/1gPhUZhes5RaExsT8kO_iatGe0guwdGa-rwMv7tH2UgE/edit?usp=sharing).

A static HTML/CSS prototype still lives at the repo root (`index.html`, `script.js`, `styles.css`) for reference; **new work targets `web/` only.**

## Stack and commands

- **Next.js 16** App Router, **React 19**, **TypeScript**, **Tailwind CSS** v4, `@tailwindcss/typography`, `react-markdown`.
- **Supabase** (`@supabase/ssr`) for auth and data.
- **PostHog** for product analytics.
- Run: see [Developer Setup](Developer-Setup) or `cd web && npm install && npm run dev`.

## Routes

| Route | Auth | Purpose |
| ----- | ---- | ------- |
| `/` | Required | Full dashboard: header + resizable sidebar/detail split |
| `/login` | Public | Email + password sign-in and sign-up |
| `/demo` | Required | Demo presentation: walkthrough, portal comparison panel |
| `/auth/callback` | — | Supabase confirmation / OAuth redirect |
| `/auth/auth-code-error` | Public | Expired confirmation link fallback |

Query param `/?demo=1` enables demo mode on the main dashboard without visiting `/demo`.

Entry: [`web/app/page.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/app/page.tsx) → [`Dashboard.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/Dashboard.tsx) inside [`DashboardContext`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/context/DashboardContext.tsx) via [`providers.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/app/providers.tsx).

## State and persistence

- **Context:** [`DashboardContext.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/context/DashboardContext.tsx) — auth, RFP feed, filters, sort, selection, saves, profile, scoring, summary generation.
- **Supabase tables:** `rfps`, `scores`, `saved_rfps` (includes `notes`, `bid_status`, `sort_position`), `contractors`, `contractor_past_projects`, `viewed_rfps` (read), `rfp_summaries` (read/write cache via `/api/summary`).
- **Local persistence:** `ResizableSplitPane` width (`localStorage`), A/B variant toggle (`localStorage`), walkthrough progress.
- **Mock data:** [`web/lib/mockData.ts`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/lib/mockData.ts) exists for local experiments but is **not imported** by the production dashboard.

## Auth

Email + password via Supabase Auth:

- Sign in / sign up: [`web/app/login/page.tsx`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/app/login/page.tsx)
- Session refresh: [`middleware.ts`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/middleware.ts) + [`lib/supabase/middleware.ts`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/lib/supabase/middleware.ts)
- Sign out: `DashboardContext.signOut()` → `/login`

## Issue mapping (as-built)

### #13 Sidebar + feed

- **Components:** `GlobalHeader`, `RfpSidebar`, `RfpFeed`, `RfpCard`, `ScoreRing`, `DashboardMainGrid`, `ResizableSplitPane`.
- **Header:** Dashboard / Saved / History navigation, profile launcher, sign-out. `+` button shows a stub toast.
- **Sidebar:** search, source/tag/date/price filters, sort (date / score), collapsible panel.
- **Feed:** paginated RFP cards from Supabase; compatibility score ring; A/B card layout via `NEXT_PUBLIC_LIST_CARD_LAYOUT`.

### #14 Detail window

- **Tabs:** Overview, Source PDF (embedded viewer), Summary (LLM via `/api/summary`, persisted to `rfp_summaries`), AI analysis (template markdown — RAG not wired), Match Details (radar from `/api/score`), **Notes** (per-saved-RFP notes + bid status — requires save first).
- **Actions:** save/unsave RFP (writes `saved_rfps`), generate summary on demand, **Add deadline to calendar** (downloads `.ics` via `AddToCalendarButton` + `lib/calendar.ts`).
- **Stubs:** hardcoded eligibility bullets; AI tab does not call `/api/rag-summary`.

### #15 Profile

- **Drawer:** overlay + right panel; Escape and backdrop close.
- **Overview tab:** industries, sub-industries, goals, past projects — saved to `contractors` + `contractor_past_projects`.
- **Documents tab:** saved RFP list with drag reorder (`sort_position`).
- **Contacts tab:** placeholder static data.
- **Help button:** restarts the walkthrough.

## Demo and walkthrough

| Feature | File | Notes |
| ------- | ---- | ----- |
| Demo route | `app/demo/page.tsx`, `DemoPageClient.tsx` | Auto-starts walkthrough |
| Demo query param | `DemoModeInit.tsx` | `?demo=1` on `/` |
| Walkthrough | `components/Walkthrough/Walkthrough.tsx` | Two scripts (normal vs demo); PostHog events |
| Portal comparison | `demo/PortalHellPanel.tsx` | Static "four portals" panel on `/demo` (lg+) |
| Sync banner | `SyncStatusBanner.tsx` | Animated fake portal sync in demo mode |

## API routes

| Endpoint | Method | Wired to UI? | Purpose |
| -------- | ------ | ------------ | ------- |
| `/api/score` | POST | Yes | Compatibility scoring → `scores` table |
| `/api/summary` | POST | Yes | OpenAI structured RFP summary |
| `/api/posthog-config` | GET | Yes | Runtime PostHog key (Vercel Preview) |
| `/api/rag-summary` | POST | No | Groq + RAG contractor-aware summary |
| `/api/profile-suggest` | POST | No | AI profile suggestions from paste/URL |
| `/api/rag-test` | POST | No | RAG retrieval test harness |

Planned but not yet exposed in UI:

| Endpoint | Method | Purpose |
| -------- | ------ | ------- |
| `/api/rfps` | GET | (covered today by direct Supabase reads in context) |
| `/api/rfps/[id]/proposal-draft` | POST | Stretch: template proposal from past performance |
| `/api/contractor` | GET/PATCH | (covered today by direct Supabase writes in context) |

## A/B testing and analytics

- **PostHog:** [`PostHogProvider`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/components/PostHogProvider.tsx) + [`lib/analytics.ts`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/lib/analytics.ts). Init from build-time `NEXT_PUBLIC_POSTHOG_KEY` or runtime `GET /api/posthog-config`.
- **List card layout:** `NEXT_PUBLIC_LIST_CARD_LAYOUT` = `headline_first` (default) or `score_first`. Set different values on two Vercel preview deployments to split testers.
- **Detail panel variants:** `DashboardVariantB.tsx` + `DetailPanelVariantB.tsx` toggled via `ABTestToggle` (localStorage). See [PostHog Midpoint Analysis](PostHog-Midpoint-Analysis).

## Known gaps (June 2026, `main` branch)

- History nav reads `viewed_rfps` on load but does not write on RFP selection.
- Notifications panel uses hardcoded seed data (`NotificationContext`).
- RAG summary API exists server-side but AI analysis tab uses template markdown.
- Contacts tab in profile drawer is placeholder UI.

**On `feat/dashboard-design-iteration` (not yet merged to `main`):** `/demo` route, `PortalHellPanel`, `SyncStatusBanner`, and `?demo=1` demo mode. Document these once the branch lands.

## Paired wiki documentation

- [System Architecture](System-Architecture) — ingestion pipeline + as-built frontend
- [Developer Setup](Developer-Setup) — env vars, pipeline commands, troubleshooting
- [Customer Discovery Summary](Customer-Discovery-Summary) — instrumentation for `web/` controls
- [Midpoint Review of Work](Midpoint-Review-of-Work) — user testing conclusions and backlog
