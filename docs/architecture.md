# System Architecture

This document describes the **planned** architecture of the Tech & Job Intelligence Agent. It will evolve as components are implemented.

---

## 1. Goals and Design Principles

| Principle                  | How it is applied                                                                 |
|----------------------------|-----------------------------------------------------------------------------------|
| Separation of concerns     | UI, API, data, automation and AI are independent layers with clear contracts.    |
| Configuration over code    | All URLs, keys and model names come from environment variables.                  |
| Secure by default          | Secrets stay server-side; Supabase row-level security (RLS) is enabled on tables. |
| Replaceable components     | The LLM and data sources sit behind service interfaces so they can be swapped.   |
| Observable and testable    | Structured logging, health checks and a dedicated `tests/` tree.                 |

---

## 2. Component Overview

```
┌───────────────────────────────────────────────────────────────────────┐
│                               Users                                   │
└───────────────────────────────┬───────────────────────────────────────┘
                                │
                    ┌───────────▼────────────┐
                    │  Frontend (React+Vite) │  Hosted on Vercel
                    └───────────┬────────────┘
                                │ REST (JSON over HTTPS)
                    ┌───────────▼────────────┐
                    │   Backend (FastAPI)    │
                    │  ┌──────────────────┐  │
                    │  │ api/  (routes)   │  │
                    │  │ services/ (logic)│──┼──────▶ Gemini API
                    │  │ models/ schemas/ │  │
                    │  │ core/ (config)   │  │
                    │  └──────────────────┘  │
                    └───────────┬────────────┘
                                │ supabase-py / SQL
                    ┌───────────▼────────────┐
                    │  Supabase (Postgres,   │
                    │  Auth, RLS)            │
                    └───────────▲────────────┘
                                │
                    ┌───────────┴────────────┐
                    │      n8n Cloud         │──────▶ Job boards, tech news,
                    │  scheduled workflows   │        RSS feeds, public APIs
                    └────────────────────────┘
```

### 2.1 Frontend: React + Vite
- Single-page application for dashboards, search and a conversational interface.
- Talks **only** to the FastAPI backend for business data. May use the Supabase anon key directly for authentication.
- Planned layout: `components/` (reusable UI), `pages/` (route-level views), `services/` (API clients), `hooks/` (shared state and data-fetching logic).

### 2.2 Backend: FastAPI
- The single entry point for business logic and all LLM calls.
- Planned layout:
  - `app/api/`: HTTP route handlers (versioned, e.g. `/api/v1/...`).
  - `app/core/`: settings loaded from the environment, logging, security helpers.
  - `app/services/`: domain logic (Gemini client, trend analysis, Supabase access).
  - `app/models/`: database or domain models.
  - `app/schemas/`: Pydantic request and response schemas.
- Keeps the Gemini API key and Supabase service-role key **server-side only**.

### 2.3 Database: Supabase
- Managed Postgres with Auth and row-level security.
- Schema changes are version-controlled as SQL files in `database/migrations/`.
- Planned core entities (draft):

| Table          | Purpose                                                       |
|----------------|---------------------------------------------------------------|
| `sources`      | Registered data sources (job boards, news feeds).             |
| `raw_items`    | Raw ingested payloads, kept for traceability and re-processing. |
| `jobs`         | Normalised job postings (title, company, location, salary).  |
| `skills`       | Canonical skill and technology catalogue.                     |
| `job_skills`   | Many-to-many link between jobs and extracted skills.          |
| `insights`     | LLM-generated summaries, trends and digests.                  |
| `user_prefs`   | (Optional) user interests, target roles, saved searches.      |

### 2.4 Workflow Automation: n8n Cloud
- Runs scheduled ingestion: fetch → clean → deduplicate → store raw data in Supabase.
- Calls a backend endpoint (for example `/api/v1/ingest` or `/api/v1/analyze`) to trigger AI processing, authenticated with a shared webhook secret.
- Can send digests or alerts by email or chat.
- Workflows are exported as JSON into `n8n-workflows/` so they are version-controlled. Credentials are **never** included in exports.

### 2.5 LLM: Google Gemini
- Accessed only through a backend service wrapper (`app/services/`), which allows:
  - prompt templates kept in one place,
  - structured (JSON) output validation with Pydantic,
  - retries, timeouts and rate-limit handling,
  - swapping models through the `GEMINI_MODEL` environment variable.
- Planned tasks: skill extraction, role classification, trend summarisation and Q&A over stored insights.

---

## 3. Key Data Flows

### 3.1 Ingestion and enrichment (automated)
```
n8n schedule ──▶ fetch sources ──▶ normalise / dedupe ──▶ Supabase.raw_items
      │
      └──▶ POST /api/v1/analyze ──▶ Gemini extraction ──▶ Supabase.jobs / skills / insights
```

### 3.2 User query (interactive)
```
User ──▶ React UI ──▶ GET /api/v1/insights ──▶ Supabase ──▶ JSON ──▶ charts / cards
User ──▶ "Ask the Agent" ──▶ POST /api/v1/chat ──▶ retrieve context from Supabase
                                               ──▶ Gemini ──▶ answer
```

---

## 4. Security Model

- **Secrets:** stored in `.env` locally, and in Vercel, Supabase and n8n environment settings in production. `.env.example` holds placeholders only.
- **Key scoping:**
  - `SUPABASE_SERVICE_ROLE_KEY` and `GEMINI_API_KEY`: backend only.
  - `VITE_SUPABASE_ANON_KEY`: safe for the browser, with access restricted by RLS.
- **Webhook authentication:** n8n → backend calls carry `N8N_WEBHOOK_SECRET`.
- **CORS:** limited to known frontend origins via `CORS_ALLOWED_ORIGINS`.

---

## 5. Deployment

| Component | Target                     | Notes                                                       |
|-----------|----------------------------|-------------------------------------------------------------|
| Frontend  | Vercel                     | Static build from `frontend/`.                              |
| Backend   | Vercel (Python serverless) | FastAPI as a serverless function. Can move to a container host if long-running jobs require it. |
| Database  | Supabase (managed)         | Migrations applied from `database/migrations/`.             |
| Workflows | n8n Cloud (managed)        | Imported from `n8n-workflows/`.                             |

CI (planned): GitHub Actions runs linting and tests on each pull request. Vercel builds preview deployments per branch.

---

## 6. Testing Strategy (planned)

- `tests/backend/`: pytest unit tests for services and API tests with FastAPI's `TestClient`. Gemini and Supabase are mocked.
- `tests/frontend/`: Vitest and React Testing Library for components and pages.
- Contract tests to make sure API schemas stay in sync with the frontend's expectations.

---

## 7. Open Decisions

- Which job and news sources to use first, and their API or terms-of-service constraints.
- Whether to add vector search (Supabase `pgvector`) for retrieval-augmented Q&A.
- Whether the backend stays on Vercel serverless or moves to a container host for long-running jobs.
