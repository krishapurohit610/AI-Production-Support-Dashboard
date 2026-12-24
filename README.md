# AI Production Support Dashboard

A learning project that brings bot status, execution logs, incidents, reports and known solutions into one place, and uses AI to explain failed runs.

**Live demo:** https://ai-production-support-dashboard-beta.vercel.app

The demo uses sample data. The backend runs on a free plan, so the first load can take a minute or more.

## Features

- Bot status dashboard
- Log monitoring with filters
- AI analysis of failed logs: explanation, likely root cause, troubleshooting steps and preventive actions
- Incidents: Open, In Progress, Resolved
- Reports: execution counts, common errors and bot performance
- Knowledge base of issues and solutions

## Tech stack

| Part | Technology |
| --- | --- |
| Frontend | React, Vite (hosted on Vercel) |
| Backend | Python, FastAPI, SQLAlchemy (hosted on Render) |
| Database | PostgreSQL (Render) |
| AI | Google Gemini API (`gemini-3-flash-preview`) |

## How AI analysis works

1. The user clicks **Analyze** on a failed log.
2. The backend reads the log from the database.
3. It sends the bot name, error type and message to Gemini.
4. Gemini returns a structured answer, which the screen displays.

AI suggestions can be wrong and should be checked by a person.

## Run locally

Backend (create `backend/.env` with `DATABASE_URL` and `GEMINI_API_KEY`):

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

`python seed.py` adds sample data. It **deletes existing data first**.

Frontend (create `frontend/.env.development` with `VITE_API_BASE_URL=http://localhost:8000`):

```bash
cd frontend
npm install
npm run dev
```

## Current limitations

- No login or user roles
- Sample data only; not connected to real bots
- AI does not yet use the knowledge base, and analysis results are not saved

## Possible next steps

- Login and roles
- Integration with UiPath Orchestrator
- Failure alerts
- Using the knowledge base to improve AI answers
