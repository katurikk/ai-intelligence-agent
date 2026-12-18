# Tech & Job Intelligence Agent

An end-to-end, AI-powered agent that collects, analyses and summarises technology trends and job-market signals, so that learners, job seekers and career mentors can make data-driven decisions about which skills to learn and which roles to target.

> **Status:** Project setup phase. No application features are implemented yet.

---

## Objectives

1. **Aggregate** tech news and job postings from multiple public sources on a schedule.
2. **Analyse** the collected data with an LLM (Google Gemini) to extract skills, roles, salary signals and emerging technologies.
3. **Store** structured, queryable insights in a managed Postgres database (Supabase).
4. **Present** trends, insights and personalised recommendations through a clean web dashboard.
5. **Automate** ingestion and reporting pipelines with n8n so the system stays current without manual effort.
6. **Demonstrate** production-grade engineering practice: clear architecture, environment-based configuration, testing and CI-friendly structure.

---

## Tech Stack

| Layer               | Technology            | Role                                                    |
|---------------------|-----------------------|---------------------------------------------------------|
| Frontend            | React + Vite          | Dashboard, search, insights and chat UI                 |
| Backend API         | Python + FastAPI      | REST API, business logic, LLM orchestration             |
| Database            | Supabase (Postgres)   | Persistent storage, auth, row-level security            |
| Workflow automation | n8n Cloud             | Scheduled scraping/ingestion, alerts, digests           |
| LLM                 | Google Gemini API     | Extraction, classification, summarisation, Q&A          |
| Version control     | Git + GitHub          | Source control, pull requests, CI                       |
| Deployment          | Vercel                | Frontend hosting (and serverless backend, if suitable)  |

---

## High-Level Architecture

```
            ┌──────────────────────┐
            │   React + Vite UI    │  (Vercel)
            └──────────┬───────────┘
                       │ HTTPS / JSON
            ┌──────────▼───────────┐        ┌──────────────────┐
            │    FastAPI Backend   │───────▶│   Gemini API     │
            └──────────┬───────────┘        └──────────────────┘
                       │
            ┌──────────▼───────────┐
            │  Supabase (Postgres) │
            └──────────▲───────────┘
                       │ writes raw + processed data
            ┌──────────┴───────────┐        ┌──────────────────┐
            │      n8n Cloud       │◀──────▶│ External sources │
            │ (scheduled workflows)│        │ (jobs, tech news)│
            └──────────────────────┘        └──────────────────┘
```

See [docs/architecture.md](docs/architecture.md) for the detailed design.

---

## Planned Features

**Phase 1: Foundation**
- Project scaffolding, configuration and environment management
- Supabase schema for sources, raw items, jobs, skills and insights
- FastAPI health check and base API structure

**Phase 2: Data ingestion**
- n8n workflows to fetch job postings and tech news on a schedule
- Deduplication and normalisation before storage

**Phase 3: AI intelligence**
- Gemini-powered skill and role extraction from job descriptions
- Trend detection (rising and declining skills or technologies)
- Natural-language summaries and weekly digests

**Phase 4: User experience**
- Dashboard with trend charts and top skills by role
- Search and filter across jobs and insights
- Conversational "Ask the Agent" interface
- Optional authentication and saved preferences via Supabase Auth

**Phase 5: Production readiness**
- Automated tests and GitHub Actions CI
- Vercel deployment with environment-specific configuration
- Logging, error handling and rate-limit protection

---

## Repository Structure

```
AI_Intelligent_Agent/
├── frontend/          # React + Vite client application
├── backend/           # FastAPI service (API, core config, services, models)
├── database/          # Supabase SQL migrations and seed data
├── n8n-workflows/     # Exported n8n workflow JSON files (version-controlled)
├── docs/              # Architecture and design documentation
├── tests/             # Backend and frontend test suites
├── .env.example       # Environment variable template (placeholders only)
├── .gitignore
└── README.md
```

---

## Getting Started

> Setup instructions will be added as each component is implemented.

1. Clone the repository.
2. Copy `.env.example` to `.env` and fill in your own credentials.
3. Follow the component-level READMEs in `frontend/`, `backend/` and `database/` (coming soon).

---

## Security

- Secrets live only in local `.env` files and in the Vercel, Supabase and n8n dashboards. They are **never** committed.
- The Supabase **service-role key** is used only server-side.
- Only `VITE_`-prefixed, non-secret values are exposed to the browser.

---

## License

To be decided.
