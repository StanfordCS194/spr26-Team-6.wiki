# PostHog midpoint analysis

Rows are limited to PostHog **`distinct_id`** values in `posthog-personas.json` (**personaa**, **personab**, **personac**): **495** of **585** rows in `posthog-midpoint.csv` (2026-05-13 UTC, mostly `spr26-team-6-mock.vercel.app`).

Instrumentation in the shipped app: `web/components/PostHogProvider.tsx` and `web/lib/analytics.ts`. After login, `posthog.identify` runs with the Supabase user id. `captureEvent` adds `list_card_layout` (**`headline_first`** whenever that property is set in this slice). `trackABTestEvent` sends only the props passed in code.

## Core flows (personaa + personab + personac)

**33** `rfp_selected`, **30** `detail_tab_changed` (variant A), **14** `rfp_save_toggled` (8 with `now_saved` true, 6 false), **26** `main_nav_changed` (**11** saved, **9** history, **6** dashboard).

## Walkthrough

**5** `walkthrough_started`, **6** `walkthrough_completed` (step index 18 on all six), **2** `walkthrough_dismissed` (steps 0 and 1, one each). **personac** accounts for **4** starts, **4** completes, and **2** dismissals; **personaa** has **1** start and **2** completes; **personab** has no walkthrough events in this extract.

## AI summary and toolbar

**personaa** accounts for all **3** `rag_summary_requested` events. **`rfp_action`** totals **26** (variant A): **9** with `action` `draft_proposal`, **8** `save`, **6** `unsave`, **3** `generate_summary`. **`ab_test_variant_viewed`** appears **25** times (variant A). **`tab_switched`** count is **0**.

## Profile

**1** `profile_saved`, from **personaa**.

## Autocapture

**291** `$autocapture` events: **282** clicks, **9** input changes, all with pathname **`/`**.

## Other PostHog defaults in this slice

**6** `$pageleave`, **9** `$web_vitals`, **10** `$rageclick`, and **`$identify`** / **`$set`** rows.

## By persona (row counts in the filtered export)

- **personaa** (267 rows): **17** `rfp_selected`, **20** `detail_tab_changed`, **14** `rfp_save_toggled`, **23** `rfp_action`, all **3** `rag_summary_requested`, **1** `profile_saved`, **1** `walkthrough_started`, **2** `walkthrough_completed`.
- **personab** (81 rows): **14** `rfp_selected`, **6** `detail_tab_changed`, **3** `rfp_action`, **41** `$autocapture`, **3** `$pageleave`.
- **personac** (147 rows): **4** `walkthrough_started`, **4** `walkthrough_completed`, **2** `walkthrough_dismissed`, **2** `rfp_selected`, **4** `detail_tab_changed`, **13** `main_nav_changed`, **101** `$autocapture`.

Source files in this wiki: `posthog-midpoint.csv`, `posthog-personas.json`.

[← Back to Midpoint Review of Work](https://github.com/StanfordCS194/spr26-Team-6/wiki/Midpoint-Review-of-Work)
