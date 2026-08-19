# Disha — Backend (FastAPI)

Serves the career-matching API. The dataset (`app/data/careers.json`) is
already built and committed — you don't need to re-run the merge script
unless you get updated O*NET source files.

## Local dev
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env      # set ALLOWED_ORIGINS to your frontend's URL
uvicorn app.main:app --reload
# → http://localhost:8000   (interactive docs at /docs)
```

## Regenerating the dataset (only if source files change)
```bash
# drop new Essential_Skills.xlsx / Software_Skills.xlsx into scripts/raw/
python scripts/build_dataset.py
```

## Endpoints
| Method | Path                    | Purpose |
|--------|--------------------------|---------|
| GET    | `/health`                | health check |
| GET    | `/assessment/questions`  | RIASEC + skill question bank |
| POST   | `/assessment/submit`     | score a student, return matches |
| GET    | `/careers`               | list/search/filter careers |
| GET    | `/careers/domains`       | list all 22 domains |
| GET    | `/careers/{soc_code}`    | single occupation detail |
| POST   | `/feedback`              | store post-results feedback |
| GET    | `/analytics`             | admin/judge dashboard data |

---

## Where to deploy the backend

Render is a solid default, but here's how it stacks up against the other
common free/cheap options for a FastAPI + SQLite app like this one:

| Platform | Free tier | Cold starts | Persistent disk | Setup effort | Notes |
|---|---|---|---|---|---|
| **Render** | Yes | ~30–60s after idle | Ephemeral on free tier (paid disk available) | Low — `render.yaml` included | Best balance for a hackathon/demo. What the rest of this guide assumes. |
| **Railway** | Trial credit, then paid | Minimal | Persistent volumes available | Low | Great DX, but no longer has a permanent free tier — good if you don't mind a few $/month. |
| **Fly.io** | Small free allowance | Minimal (always-on possible) | Persistent volumes available | Medium — needs a `fly.toml` + Dockerfile | Better if you want the SQLite DB to actually persist for free; more config than Render. |
| **PythonAnywhere** | Yes | None (always-on) | Persistent | Medium — less FastAPI-native, easier for plain WSGI apps | Not ideal for ASGI/FastAPI; skip unless you're already using it. |
| **Google Cloud Run** | Generous free tier | Can cold-start | Stateless (no persistent disk) | Higher — needs a Dockerfile + gcloud setup | Scales well, but SQLite won't persist between instances — you'd need Cloud SQL. |

**Recommendation:** start with **Render** (steps below) since a demo
doesn't need 24/7 uptime and the setup is fastest. If you outgrow the free
tier's ephemeral disk (i.e. you want feedback/submissions to survive
restarts), move `app/core/storage.py` to a hosted Postgres — **Render
Postgres** or **Supabase**'s free tier both work with only that one file
changing.

### Deploy to Render
1. Push this repo to GitHub.
2. [render.com](https://render.com) → **New → Web Service** → connect the repo.
3. Render auto-detects `render.yaml`. If not, set manually:
   - Root directory: `backend` (if this is part of a monorepo)
   - Build command: `pip install -r requirements.txt`
   - Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
4. Set env var `ALLOWED_ORIGINS` to your Vercel frontend URL (you can update
   this after deploying the frontend).
5. Deploy → note your URL, e.g. `https://career-guide-api.onrender.com`.
6. Check `https://<your-url>/health` returns `{"status": "healthy"}`.

### Deploy to Fly.io instead (if you want persistent storage for free)
```bash
fly launch          # generates fly.toml, detects Python
fly volumes create data --size 1     # persistent disk for SQLite
# mount the volume at /data in fly.toml, then update DB_PATH in
# app/core/storage.py to write there
fly deploy
```

## Folder structure
```
app/
├── main.py            FastAPI app, CORS, router registration
├── models.py           Pydantic request/response schemas
├── core/
│   ├── matching.py      RIASEC scoring + affinity/skill-gap engine
│   └── storage.py       SQLite persistence (submissions, feedback, analytics)
├── routers/
│   ├── assessment.py
│   ├── careers.py
│   └── feedback.py
└── data/
    ├── careers.json      merged O*NET dataset (generated, committed)
    ├── domain_meta.py     RIASEC vectors + India education mapping
    └── questions.json     question bank
scripts/
├── build_dataset.py       merges raw O*NET files → careers.json
└── raw/                   put Essential_Skills.xlsx + Software_Skills.xlsx here
```
