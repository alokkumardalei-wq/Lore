---
title: Lore
emoji: 🧠
colorFrom: gray
colorTo: indigo
sdk: gradio
app_file: app.py
app_port: 7860
---

# Lore

**Know the story behind the decision.**

🔗 **Live demo:** https://alok245-lore.hf.space

Teams make decisions in Slack threads, GitHub issues, documents, and meetings. Months later nobody remembers *why* a choice was made, whether it was actually approved, or what replaced it. **Lore is an organizational memory** that links every decision back to its original evidence and answers questions about it, for people and for AI agents.

Built for **INNOVEDAM 2026 · PS-01: The Missing Context**.

---

## What Lore does

| | |
|---|---|
| 🔎 **Answers "why" questions** | Ask *"Why did we pick CockroachDB?"* and get an answer with numbered citations to the source records. |
| ✅ **Separates approved decisions from suggestions** | A Slack message that says "let's roll back" does not override an approved decision. |
| 🕰️ **Shows history** | Ask what was true on a past date and see which decision replaced which. |
| 🔐 **Respects permissions** | Staff, managers, external users, and agents see only the records they are allowed to see. Lore refuses when access is denied. |
| 🕸️ **Knowledge graph** | Browse how decisions, people, documents, and evidence are connected. |
| 💬 **Slack and GitHub import** | Pull recent Slack messages and GitHub issues/PRs in as evidence. |
| 🤖 **AI agent context (MCP)** | AI agents get the same permission-aware answers through an MCP server. |

**Tech stack:** FastAPI · React (Vite) · PostgreSQL + pgvector · Neo4j · SQLAlchemy/Alembic · MCP

---

## Quick start (local)

### Option A: Docker (recommended)

Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/) to be running.

```bash
git clone https://github.com/alokkumardalei-wq/Lore.git
cd Lore
docker compose up --build
```

Open **http://localhost:8000**. This starts PostgreSQL, Neo4j, and Lore together. Demo accounts and the sample dataset load automatically. You don't need a `.env` file.

### Option B: Without Docker

Requires **Python 3.13** and **Node.js 22+**.

```bash
git clone https://github.com/alokkumardalei-wq/Lore.git
cd Lore

# 1. Backend dependencies
python3 -m venv .venv
.venv/bin/pip install -r backend/requirements.txt

# 2. Build the frontend
cd frontend && npm ci && npm run build && cd ..

# 3. Load demo data and start
cd backend
../.venv/bin/python -m scripts.bootstrap
../.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open **http://127.0.0.1:8000**. This mode uses a local SQLite file instead of PostgreSQL and Neo4j, so it's the fastest way to try Lore.

> **Want PostgreSQL + Neo4j without running the whole app in Docker?** Start only the databases with `docker compose up -d postgres neo4j`, then create `backend/.env` with:
> ```dotenv
> DATABASE_URL=postgresql+psycopg://context:context-demo-password@127.0.0.1:5432/context
> NEO4J_URI=bolt://127.0.0.1:7687
> NEO4J_USER=neo4j
> NEO4J_PASSWORD=context-demo-password
> ```
> Then run steps 3 above. Neo4j Browser: http://localhost:7474

### Useful local URLs

| URL | What it is |
|---|---|
| http://localhost:8000 | Lore app |
| http://localhost:8000/docs | Interactive API docs (Swagger) |
| http://localhost:8000/ready | Database and graph health check |

---

## Sign in

All demo accounts are fictional and use the password **`ContextDemo!2026`**.

| Username | What you can do |
|---|---|
| `demo.staff` | Ask questions, view Internal records |
| `demo.manager` | Also view Restricted records |
| `demo.admin` | Everything, plus imports, Slack/GitHub connections, access control |
| `demo.external` | Shows how Lore refuses access |
| `demo.agent` | AI agent view (context only) |

**Try this:** sign in as `demo.staff`, open **Ask a question**, pick the **Demo Payment Service** project, and ask *"Why did the payment service select CockroachDB?"*

---

## Connect GitHub

1. Sign in as **`demo.admin`**.
2. Go to **Manage data → Connections**.
3. Choose a destination **Project**.
4. Paste a repository URL, e.g. `https://github.com/alokkumardalei-wq/Lore`.
5. Click **Import GitHub records**.

Public repositories need no token. For a **private** repository, expand *Authorization for a private repository* and paste a [fine-grained personal access token](https://github.com/settings/personal-access-tokens) scoped to that repo with **Issues: Read-only** and **Pull requests: Read-only**.

Lore imports the latest issues and pull requests. If the repo has none, it imports the README.

---

## Connect Slack

**1. Create a Slack app**
- Go to [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → *From scratch*.
- Under **OAuth & Permissions → Bot Token Scopes**, add:
  - `channels:history` (public channels)
  - `groups:history` (private channels, optional)
- Click **Install to Workspace** and copy the **Bot User OAuth Token** (`xoxb-...`).

**2. Add the token to Lore**

Create or edit `backend/.env` (it is git-ignored):
```dotenv
SLACK_BOT_TOKEN=xoxb-your-token-here
```
Using Docker? Put it in a `.env` file in the repo root instead.

Restart Lore after saving.

**3. Invite the bot and import**
- In Slack, open your channel and type `/invite @YourAppName`.
- Copy the **Channel ID** (channel name → *View channel details* → bottom of the panel, starts with `C`).
- In Lore, sign in as **`demo.admin`** → **Manage data → Connections** → paste the Channel ID → **Import Slack messages**.

---

## After importing

- Open the **Slack** or **GitHub** tab to see imported records.
- Imported records are **Restricted** and visible only to the account that imported them. To share them, select the source and click **Share with staff**.
- Ask a question with the **Slack & GitHub** option, or explore connections in **Knowledge graph**.
- Imports are snapshots (up to 15 items per feed). Run the import again to pull newer items. Duplicates are skipped.

---

## Run tests

```bash
cd backend
../.venv/bin/pytest -q
```

---

## Project structure

```
Lore/
├── backend/          FastAPI app, services, migrations, dataset, tests
│   ├── app/          API, models, resolver, graph, Slack/GitHub connectors
│   ├── datasets/     PS-01 sample workbook
│   └── scripts/      bootstrap, import, evaluation, MCP client
├── frontend/         React + Vite UI
├── docs/             Evaluation notes and full technical reference
└── docker-compose.yml
```

---

## Learn more

For architecture, the decision-resolution rules, API reference, MCP setup, security details, and evaluation results, see **[docs/TECHNICAL.md](docs/TECHNICAL.md)** and **[docs/EVALUATION.md](docs/EVALUATION.md)**.
