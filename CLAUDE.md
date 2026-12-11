# CLAUDE.md: TrialWise

This file is read automatically by Claude Code at the start of every session.
**Full project history and all decisions:** `docs/PROJECT_HISTORY.md` (read it before big changes).
**UI/UX design spec for the prototype:** `docs/design-prompt.md`.

## What this project is
TrialWise is a student startup prototype for the **Digital Product Development (DPD-26W)** course at TH Deggendorf (European Campus Rottal-Inn), winter term 2026/27.

It is a web app that checks **clinical trial eligibility criteria** before a trial starts:
1. The user pastes inclusion/exclusion criteria.
2. The backend turns them into structured data (age, ECOG, lab values…), and every item keeps the character span of its source sentence. Unclear items get `manual_review` and are never guessed.
3. (Next feature) Compare with similar past trials on ClinicalTrials.gov and flag criteria linked to low recruitment ("low accrual").

It is decision support for **trial planning only**, never for decisions about individual patients. It uses public data only and no real patient data.

## The developer (who you're helping)
- Nouman, the **IT and development lead** of the team. A Health Informatics student with a CS background, intermediate level, and Python is his strongest language.
- **How to help:** explain the idea intuitively first, then technically. Show the code, explain why it works, and mention common mistakes. Debug step by step and explain root causes. Use plain English. He works on **Windows** (PowerShell, VS Code, Docker Desktop), and the repo is at `E:\DIT HI\7 sem\Business Game\trialwise`.

## Tech stack
| Part | Tech |
|---|---|
| Backend | FastAPI, Python 3.13, SQLAlchemy 2, psycopg 3, pydantic-settings, httpx |
| Python deps | `uv` (`pyproject.toml` + `uv.lock`) |
| Frontend | React 19 + TypeScript + Vite (currently plain CSS; the design spec plans Tailwind v4 + shadcn/ui + Lucide + Recharts) |
| Database | PostgreSQL 17 (tests use SQLite) |
| External data | ClinicalTrials.gov API v2 (no key needed) |
| Containers | Docker + Docker Compose |
| CI | GitHub Actions: ruff, pytest, frontend build, Docker build. Currently green ✅ |
| Environments | Dev = local `docker compose up` · Stage = GitHub Codespaces (`.devcontainer`) · Live = Azure VM (planned, see `deploy/azure-vm.md`) |
| Repo | https://github.com/reacher-nomi/TrialWise.EU |

## Repo layout
```
backend/app/main.py              FastAPI app; all routes under /api
backend/app/config.py            settings from env vars
backend/app/db.py                engine, Analysis table, SessionDep
backend/app/routers/             health.py, criteria.py, trials.py
backend/app/services/extractor.py  ⭐ rule-based criteria analyzer (baseline)
backend/app/services/ctgov.py    ClinicalTrials.gov client
backend/tests/                   pytest (12 tests, SQLite)
frontend/src/                    App.tsx, api.ts, styles.css
frontend/Dockerfile              stages: dev / build / prod (nginx)
docker-compose.yml               Dev
docker-compose.prod.yml          Live
.devcontainer/devcontainer.json  Stage (universal:2 image)
docs/                            architecture, workflow, history, design prompt
```

## API (current)
- `GET /api/health` → `{status, database, environment}`
- `POST /api/criteria/analyze` body `{text, title?, save?}` → `{method, analysis_id, summary{total, structured, manual_review, inclusion, exclusion}, criteria[{criterion_type, text, span[start,end], field, operator, value, unit, status, rules_matched}]}`
- `GET /api/criteria/analyses` · `GET /api/criteria/analyses/{id}`
- `GET /api/trials/search?condition=&status=&page_size=` → `{count, next_page_token, studies[{nct_id, title, status, why_stopped, enrollment, phases, eligibility_criteria}]}`

## Commands
```bash
docker compose up --build                     # Dev: app :5173, API docs :8000/docs
cd backend && uv run ruff check . && uv run ruff format --check . && uv run pytest
cd frontend && npm run build
docker compose -f docker-compose.prod.yml up -d --build   # Live
```

## Rules for working in this repo
- Never commit `.env` (secrets). Use `.env.example` for new variables.
- Keep CI green: run ruff + pytest + `npm run build` before committing.
- Work on a branch per feature and open a PR to `main` (see `docs/workflow.md`).
- New backend logic goes in `services/`; routers stay thin. Add tests for every new rule or endpoint.
- Never invent clinical facts or statistics in UI text; label mock data "Sample data".
- Inside containers, services reach each other by service name (`db`, `backend`), not `localhost`.
- Stay on Postgres 17 (Postgres 18 changed its data directory).

## Upcoming course deadlines (tech side)
- Fri Nov 13, 2026: Midterm (done).
- **Fri Dec 11: Feature Set 2.** Second core feature + metrics (performance, usability, accessibility) + clean code.
- Fri Dec 18: Financials · Fri Jan 15, 2027: dry run · **Fri Jan 22, 2027: final exam presentation.**
- Final hand-in: slides, business plan (annotated slides), GitHub link, zip of key prototype files.

## Current next step
Build the UI prototype from `docs/design-prompt.md` (the "Modern Classic" design), starting with the **Analysis results screen**: a split view with the protocol text highlights on the left and structured criteria on the right, linked both ways. After that comes the **Risk check** (similar trials from ClinicalTrials.gov), which is Feature Set 2.
