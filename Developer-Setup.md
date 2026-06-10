# Developer setup

How to run the GovBid **ingestion pipeline** (Python) and the **Next.js dashboard** (`web/`) from a fresh clone. Canonical repo instructions also live in [`SETUP.md`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/SETUP.md) and [`web/README.md`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/web/README.md).

## Prerequisites

- [Miniconda or Anaconda](https://docs.conda.io/en/latest/miniconda.html)
- Python 3.11 (via conda below)
- Node.js 20+ (for `web/`)
- Git access to [spr26-Team-6](https://github.com/StanfordCS194/spr26-Team-6)

## Part 1: Python ingestion pipeline

### 1. Create the conda environment

From the repo root:

```bash
conda create -n cs194 python=3.11 -y
conda activate cs194
pip install -r requirements.txt
python -m playwright install chromium
```

### 2. Configure credentials

Create a `.env` file at the repo root (loaded by `run_pipeline.py`):

| Variable | Required for | Notes |
| -------- | ------------ | ----- |
| `SUPABASE_URL` | Ingest | Project URL from Supabase dashboard |
| `SUPABASE_SERVICE_ROLE_KEY` | Ingest | Service role key — server/CI only, never in the browser |
| `OPENAI_API_KEY` | Process | LLM summaries; falls back to heuristics if missing |
| `BIDNET_USERNAME` / `BIDNET_PASSWORD` | BidNet (opt-in) | Free vendor account at [BidNet California](https://www.bidnetdirect.com/california) |
| `SAM_GOV_API_KEY` | SAM.gov (manual) | [SAM.gov API key](https://sam.gov/content/api); quota-limited |

### 3. Run the pipeline

One source at a time (scrape → normalize → Supabase upsert):

```bash
python run_pipeline.py eProcure
python run_pipeline.py planetbids --scraper-arg=--all-portals --no-drive
python run_pipeline.py bidnet          # needs BIDNET_USERNAME/PASSWORD
python run_pipeline.py sam             # manual; API quota
```

**Daily public ingest** (Cal eProcure + all PlanetBids portals — matches GitHub Actions):

```bash
bash scripts/daily_ingest_public.sh
```

Opt-in gated sources:

```bash
DAILY_INGEST_SAM=1 bash scripts/daily_ingest.sh
DAILY_INGEST_BIDNET=1 bash scripts/daily_ingest.sh
```

**PDF-first contract:** rows without at least one document URL are skipped at upsert. The dashboard only lists RFPs with `pdf_url_1` set. Apply migration `supabase/migrations/20260603000001_rfps_pdf_status.sql` for the `pdf_status` column.

### 4. GitHub Actions (scheduled ingest)

Workflow: [`.github/workflows/daily-ingest.yml`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/.github/workflows/daily-ingest.yml) — runs daily at 14:00 UTC. Required secrets: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`.

## Part 2: Next.js dashboard (`web/`)

### 1. Install and run

```bash
cd web
npm install
cp .env.example .env.local   # fill in Supabase + optional keys
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Unauthenticated users redirect to `/login`.

### 2. Environment variables

| Variable | Required | Purpose |
| -------- | -------- | ------- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Browser-safe anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server routes | Score cache, RAG embeddings |
| `OPENAI_API_KEY` | Server routes | `/api/summary`, `/api/score`, `/api/profile-suggest` |
| `GROQ_API_KEY` | Server routes | `/api/rag-summary`, `/api/rag-test` |
| `NEXT_PUBLIC_POSTHOG_KEY` | Optional | Product analytics (local) |
| `POSTHOG_PROJECT_API_KEY` | Optional | Runtime PostHog key on Vercel Preview |
| `NEXT_PUBLIC_LIST_CARD_LAYOUT` | Optional | `headline_first` (default) or `score_first` for A/B |

### 3. Routes

| Route | Purpose |
| ----- | ------- |
| `/` | Main dashboard (Supabase-backed feed, scoring, saves) |
| `/login` | Email + password auth |
| `/demo` | Demo mode with walkthrough and portal comparison |
| `/?demo=1` | Enables demo mode on the main dashboard |

### 4. Production check

```bash
npm run build
npm run start
```

## Troubleshooting

**`ImportError: cannot import name 'create_client' from 'supabase'`** — re-run `pip install -r requirements.txt`.

**`Playwright is required`** — run `python -m playwright install chromium`.

**Dashboard shows no RFPs** — confirm pipeline ingest succeeded and rows have `pdf_url_1` set; check Supabase `rfps` table for `status = 'active'` and `is_relevant = true`.

**Scoring never completes** — verify `OPENAI_API_KEY` and `SUPABASE_SERVICE_ROLE_KEY` in `web/.env.local`.

See [`SETUP.md`](https://github.com/StanfordCS194/spr26-Team-6/blob/main/SETUP.md) for additional pipeline troubleshooting.

## Related wiki pages

- [System Architecture](System-Architecture) — end-to-end diagrams and as-built status
- [Frontend Implementation Plan](Frontend-Implementation-Plan) — component map and API surface
- [PostHog Midpoint Analysis](PostHog-Midpoint-Analysis) — analytics setup and persona data
