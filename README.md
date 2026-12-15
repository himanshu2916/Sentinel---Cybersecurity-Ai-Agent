# SENTINEL — Agentic AI-Powered Cybersecurity Incident Response Platform

SENTINEL is a multi-agent Security Operations (SOC) platform that ingests
synthetic and real-world security logs, detects suspicious activity with
deterministic rules, correlates events into incidents, and runs an
LLM-orchestrated investigation pipeline — ending in a **human-in-the-loop
approval** before any response action is executed (simulated) and verified.

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion
        SYN["Synthetic log generator<br/>(5 attack scenarios + benign)"]
        RAW["Real log ingestion<br/>(syslog · Apache · JSON · webhooks)"]
        RPL["Attack replay<br/>(deterministic demo scenarios)"]
    end

    subgraph Detection["Deterministic Detection (rules engine)"]
        RULES["11 explainable rules<br/>sliding-window correlation"]
        MITRE["MITRE ATT&CK mapping"]
    end

    subgraph Orchestration["LangGraph Multi-Agent Pipeline"]
        CORR["correlate"] --> CLS["classify"] --> RISK["risk assess"]
        RISK --> INTEL["threat intel + RAG"] --> PLAN["response plan<br/>(playbook memory)"]
        PLAN --> REP["report writer"] --> CRIT["critic / skeptic"]
    end

    subgraph Knowledge["RAG Knowledge Base (ChromaDB)"]
        KB[("MITRE techniques ·<br/>IR runbooks · past reports")]
    end

    subgraph HITL["Human-in-the-Loop"]
        AUTH["JWT auth · analyst/admin roles"]
        APPROVE{"analyst decision"}
        EXEC["simulated executor<br/>+ verification + rollback"]
    end

    subgraph Outputs
        ALERT["webhook alerts<br/>(risk ≥ threshold)"]
        AUDIT["immutable audit log"]
        UI["React SOC dashboard<br/>charts · heatmap · chat · metrics"]
    end

    SYN --> RULES
    RAW --> RULES
    RPL --> RULES
    RULES --> MITRE --> CORR
    KB -.->|retrieval| INTEL
    KB -.->|few-shot precedent| PLAN
    CRIT --> APPROVE
    AUTH --> APPROVE
    APPROVE -->|approve| EXEC
    APPROVE -->|reject| AUDIT
    EXEC --> AUDIT
    RISK -.->|critical| ALERT
    Orchestration --> UI
```
<div align="center">

# 🛡️ SENTINEL
### Autonomous AI-Powered Cybersecurity Incident Response Agent

**Detect. Analyze. Correlate. Respond.**

An intelligent cybersecurity system designed to detect suspicious activities, investigate threats, correlate security events, and recommend incident response actions with human-in-the-loop approval.

<br/>

<a href="https://sentinel-cybersecurity-ai-agent.onrender.com">
  <img src="https://img.shields.io/badge/🚀_EXPLORE_LIVE_DEMO-00C853?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>

</div>

---

### 🌐 Live Deployment

| Resource | Link |
|---|---|
| 🚀 Live Application | [Launch SENTINEL](https://sentinel-cybersecurity-ai-agent.onrender.com) |
| 💻 Source Code | [GitHub Repository](YOUR_GITHUB_REPOSITORY_URL) |

> **Note:** The application is hosted on Render. The initial load may take a little longer if the service has been inactive.
### Investigation sequence

```mermaid
sequenceDiagram
    participant Feed as Log Feed
    participant Rules as Rule Engine
    participant Graph as LangGraph Agents
    participant KB as ChromaDB (RAG)
    participant LLM as OpenRouter LLM
    participant Analyst as SOC Analyst
    participant Exec as Response Executor

    Feed->>Rules: security events
    Rules->>Rules: deterministic detection + MITRE mapping
    Rules->>Graph: suspicious events
    Graph->>Graph: correlate → classify → risk → intel → plan → report → critic
    Graph->>KB: retrieve technique docs & runbooks
    KB-->>Graph: grounded context
    Graph->>LLM: classification / risk / plan / report / critique
    LLM-->>Graph: reasoning + recommendations
    Graph->>Analyst: incident report (awaiting approval)
    Analyst->>Graph: approve / reject / annotate (JWT)
    Graph->>Exec: execute approved actions (simulated)
    Exec->>Exec: verify + audit + index report into KB
    Exec-->>Analyst: verified / rolled back
```

Design principle: **detection and risk scoring are deterministic**
(reproducible, auditable); **the LLM handles contextual reasoning** — threat
classification, risk explanation, threat-intel briefing, response planning,
incident reports, critic review, and analyst chat. The system degrades
gracefully to heuristics when the LLM is unavailable or rate-limited.

## Features

- **Multi-agent investigation** — LangGraph pipeline with specialized agents
- **RAG knowledge base** — ChromaDB vector store seeded with MITRE ATT&CK
  techniques and IR runbooks; approved reports are indexed for retrieval
- **Analyst chat** — multi-turn Q&A grounded in incident data + KB context
- **Playbook memory** — analyst approve/reject decisions feed few-shot
  precedent into future response planning
- **Critic agent** — skeptical reviewer challenges conclusions pre-approval
- **Real log ingestion** — syslog, Apache combined, JSON lines, native schema
- **Alert fatigue metrics** — precision/recall/F1 vs synthetic ground truth
- **Webhook alerting** — Slack-compatible alerts above a risk threshold
- **Response rollback** — undo executed actions (unblock entities)
- **Audit log** — immutable trail of analyst decisions and agent actions
- **JWT auth + roles** — analyst/admin accounts gate response actions
- **MITRE ATT&CK heatmap** — tactic × technique detection coverage
- **Attack replay** — deterministic scenario replay for demos
- **Report export** — download incident reports as Markdown
- **Docker Compose** — one-command deployment

## Tech stack

| Layer | Tech |
|---|---|
| Agents / orchestration | Python, LangGraph |
| LLM | OpenRouter API (model fallback chain) |
| Vector DB | ChromaDB (ONNX MiniLM embeddings) |
| Backend | FastAPI, SQLAlchemy, JWT (HS256) |
| Database | SQLite (dev) / any SQLAlchemy URL (Postgres) |
| Frontend | React + Vite + Chart.js |
| Tests | pytest (20 tests) |

## Quick start

### Local

```bash
# Backend
cd backend
python -m venv .venv && .venv\Scripts\activate   # Windows
pip install -r requirements.txt
copy .env.example .env    # add OPENROUTER_API_KEY
uvicorn app.main:app --reload --port 8000

# Frontend
cd frontend
npm install
npm run dev    # http://localhost:5173 (proxies /api to :8000)
```

Sign up with any username/password on the login screen (analyst role), or use
the seeded dev accounts: `analyst / analyst123` · `admin / admin123`.

### Docker

```bash
cd sentinel
docker compose up --build
# dashboard: http://localhost:8080 · api: http://localhost:8000
```

Set `OPENROUTER_API_KEY` in the environment or a `.env` file at the repo root.

### Deploy to Render (free tier, manual web services)

Deploy as two **Web Services** (New → Web Service) from this repo:

**1. Backend — `sentinel-backend`**

- Root Directory: `backend` · Runtime: **Docker** · Instance: **Free**
- Health Check Path: `/api/health`
- Env vars:
  - `OPENROUTER_API_KEY` — your key from openrouter.ai (required)
  - `OPENROUTER_MODEL` — `google/gemma-4-31b-it:free`
  - `AUTH_SECRET` — any random string

**2. Frontend — `sentinel-frontend`**

- Root Directory: `frontend` · Runtime: **Docker** · Instance: **Free**
- Env var `BACKEND_URL` — defaults to `https://sentinel-backend.onrender.com`
  in the image, so if you name the backend `sentinel-backend` you can skip
  this. Otherwise set it to the backend's public URL and redeploy.

Then open the frontend's `onrender.com` URL — the dashboard is live.

Free-tier caveats:

- **Data is ephemeral** — Render free services have no persistent disk, so
  SQLite + ChromaDB reset whenever the backend restarts (every ~15 min idle
  spin-down or redeploy). Use the dashboard's **Replay** / **Ingest** buttons
  to regenerate demo incidents.
- **Cold starts** — after ~15 min idle both services sleep; the first visit
  takes ~30–60s while they wake.
- For persistent data, upgrade the backend to a paid plan (disks require
  Starter+) or point `DATABASE_URL` at a free hosted Postgres (e.g. Neon).
  ChromaDB would still be ephemeral.

### Tests

```bash
cd backend
pip install -r requirements-dev.txt
python -m pytest tests -q
```

## API endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/login` · `/api/auth/register` | JWT login / sign-up |
| GET | `/api/health` | health + LLM status |
| GET | `/api/stats` · `/api/stats/timeseries` | dashboard aggregates |
| GET | `/api/metrics/alerts` | precision/recall/F1 vs ground truth |
| GET | `/api/mitre` | ATT&CK technique counts for heatmap |
| GET | `/api/audit` | immutable audit trail |
| GET | `/api/events` | events (`?suspicious_only=true`) |
| GET/POST | `/api/incidents` | list / detail / approve / reject / rollback / chat |
| GET | `/api/incidents/{id}/report` | download Markdown report |
| POST | `/api/ingest` | synthetic batch `{count, attack_rate}` |
| POST | `/api/ingest/raw` | real logs `{format, payload}` |
| POST | `/api/replay` | replay scenario `{scenario}` |
| POST | `/api/ingest/start` `/stop` | continuous feed toggle |
| GET | `/api/knowledge/search` · `/stats` | RAG knowledge base |
| GET | `/api/decisions` | playbook memory (analyst precedents) |

## Project layout

```
sentinel/
├── backend/app/
│   ├── agents/        # agent implementations + LangGraph orchestration
│   ├── api/           # FastAPI routes + auth deps
│   ├── core/          # config, schemas, db, LLM client, JWT auth
│   ├── detection/     # log generator, rule engine, real-log parsers
│   └── services/      # pipeline, knowledge (RAG), chat, notify
├── backend/tests/     # pytest suite
├── frontend/src/      # React SOC dashboard
└── docker-compose.yml
```

## Tech Stack

| Layer | Technology |
|---|---|
| Agent orchestration | Python, LangGraph |
| LLM | OpenRouter API (free-tier model fallback chain) |
| RAG / vector store | ChromaDB |
| Backend | FastAPI, SQLite |
| Frontend | React, Vite, Chart.js |
| Auth | JWT (python-jose, bcrypt) |
| Testing | pytest |
| Deployment | Docker, Docker Compose, nginx |

---

<p align="center">
  <b>Agents that investigate. Humans who decide. Audits that never forget.</b><br>
  <sub>SENTINEL — because the best security operations center is one that learns from every incident.</sub>
</p>
