# Nodewright

**Build AI agents and workflows on a visual canvas, run them reliably, and keep people in charge of what they do.**

Nodewright is a self-hosted workflow automation platform in the style of n8n, built around AI agents. You draw a
workflow from blocks or describe it in plain English. It can read company data, call AI models and other apps, wait
for a person to approve, and then act. Every run is recorded with its steps, its cost and who approved what.

> **About the name:** the app and its code still use the earlier names **Hephaestus** (product and assistant) and
> **AgentForge** (packages and `AGENTFORGE_*` settings). They all refer to this project.

## What you can build with it

- **Scheduled reports:** every weekday at 9 AM, search the news, write a briefing and create a follow-up task.
- **Triage:** classify incoming tickets, leads or emails and send each one to the right team.
- **Questions on company data:** "Which invoices are more than 30 days overdue?", answered from your own database.
- **Document work:** read PDFs, scans and Word files, pull out fields, and summarise with sources.
- **Chat agents:** a front agent that passes each question to the right specialist agent.

## Features

### Build
- Drag-and-drop canvas with 63 block types: triggers, AI, data, flow control and integrations
- An assistant that drafts or edits a workflow from plain English
- 27 built-in integrations, plus a general HTTP Request block
- Test a single step or the whole workflow; every save is a version, and triggers only run the published one

### Run
- Durable execution on [Temporal](https://temporal.io): a run survives restarts and can wait days for an approval
- Manual, schedule, webhook and chat triggers
- Human approval steps, a task inbox, and agents that delegate to other agents

### Connect data
- Read-only connections to company databases, with masking of personal fields
- Business objects ("invoice", "patient") mapped to real tables, so the AI never writes SQL
- Knowledge bases with cited answers; embeddings are computed inside your deployment
- Works with MCP in both directions: agents can use MCP tools, and MCP clients such as Claude or Cursor can use a
  workspace's tools

### Govern
- Token use and cost per run, agent and model, with workspace quotas
- Encrypted key vault, roles and permissions, and two-step sign-in
- Tamper-evident audit log, and a kill switch for one agent or a whole workspace

### Integrations

| Area | Services |
|---|---|
| Communication and email | Slack, Discord, Gmail, Resend |
| Documents and productivity | Google Drive, Google Sheets, Notion, Airtable, Asana, ClickUp, Linear, Monday, Typeform |
| Developer | GitHub, GitLab, Vercel, Sentry, Cloudflare (read-only) |
| Sales, marketing and payments | HubSpot, Webflow, Brandfetch, Stripe (read-only) |
| Search and web | Tavily, Serper, Exa, Firecrawl, Wikipedia |

## How it works

A workflow is stored as data (JSON), not code. The compiler checks it before anything runs, and the worker then
executes it one step at a time.

```mermaid
flowchart LR
    U[Browser] --> W["Web<br/>Next.js, React Flow"]
    W --> A["API<br/>FastAPI"]
    A --> DB[("PostgreSQL<br/>or SQLite")]
    A --> R[(Redis)]
    A --> T[Temporal]
    T --> K["Worker<br/>Python"]
    K -->|"keys and data, per step"| A
    K --> X["AI models, Slack,<br/>GitHub, ..."]
```

| Folder | What it does |
|---|---|
| `Hephaestus/apps/web` | Canvas editor, assistant chat and all pages (Next.js 15, React 19) |
| `Hephaestus/apps/api` | Accounts, workflows, key vault, company data and triggers (FastAPI, SQLAlchemy) |
| `Hephaestus/apps/worker` | Runs workflows and calls models and services (Temporal) |
| `Hephaestus/apps/core` | Shared rules: block registry, compiler, expressions, connectors, masking |
| `Hephaestus/infra` | Docker Compose files, Caddy config and backup script |
| `Hephaestus/demo` | Medical office demo: eight agents on synthetic patients |

## Quick start (Docker)

You need [Docker](https://docs.docker.com/get-docker/) with Compose, and a key for an AI provider
([Groq](https://console.groq.com), Anthropic, or any OpenAI-compatible service).

**1. Get the code and create your settings file**

```bash
git clone https://github.com/jeorgeiiii/DRI-F.git
cd DRI-F/Hephaestus
cp .env.example .env
```

**2. Edit these lines in `.env`**

```ini
# Or use ANTHROPIC_API_KEY, or the HEPHAESTUS_API_* settings
GROQ_API_KEY=your-key
# Paste the output of the first command below
CREDENTIALS_MASTER_KEY=
# Paste the output of the second command below
INTERNAL_API_TOKEN=
# Local use only: any email address may sign up, with no confirmation email
SIGNUP_ALLOWED_DOMAINS=*
EMAIL_VERIFICATION_REQUIRED=false
```

Keep comments on their own lines; the worker reads a comment after a value as part of the value.

```bash
python -c "import os,base64;print(base64.urlsafe_b64encode(os.urandom(32)).decode())"
python -c "import secrets;print(secrets.token_urlsafe(48))"
```

**3. Start everything**

```bash
docker compose --env-file .env -f infra/docker-compose.yml up --build
```

Keep `--env-file .env`: without it, your sign-up settings may be ignored.

| Open | Address |
|---|---|
| App | http://localhost:3000 |
| API docs | http://localhost:8000/docs |
| Temporal UI | http://localhost:8233 |

Sign up with any email address and a password of at least 15 characters.

### Your first workflow

1. Save your AI provider key on the **Saved keys** page.
2. Create a workflow: **Start → AI Agent → End**.
3. In the AI Agent block, choose your key and write a prompt.
4. Save, then **Run**. Open a step to see its input, output and cost.

## Development

Besides Docker, you need Python 3.12+, [uv](https://docs.astral.sh/uv/) and Node.js 22.

On macOS, `./dev.sh` starts everything. On any system, set up `.env` as above, then run this from `Hephaestus/`:

```bash
docker compose --env-file .env -f infra/docker-compose.yml up -d temporal redis
```

Then start each part in its own terminal, also from `Hephaestus/`:

```bash
cd apps/api && uv run uvicorn app.main:app --reload --port 8000
cd apps/worker && uv run python main.py
cd apps/web && npm ci && npm run dev
```

This setup uses SQLite, so it needs no database server.

### Tests

Run each line from `Hephaestus/`:

```bash
(cd apps/core && uv run --with pytest --with jinja2 pytest -q)
(cd apps/api && uv sync --extra dev && uv run pytest -q)
(cd apps/worker && uv run --with pytest --with pytest-asyncio pytest -q)   # downloads a Temporal test server once
(cd apps/web && npm ci && npx tsc --noEmit)
```

## Deployment

[`docs/DEPLOY.md`](Hephaestus/docs/DEPLOY.md) covers a single Ubuntu server with HTTPS, backups and updates. In
production mode the API refuses to start while a setting is unsafe, for example open sign-up.

## Project status

In active development. Known limits today:

- Most integrations are tested offline only. Serper, Tavily, Wikipedia and Vercel have been tried with real keys.
- Company databases: PostgreSQL works out of the box. MySQL also needs the `pymysql` driver installed.
- Google, GitHub, Slack, Microsoft and LinkedIn sign-in need your own OAuth app, set in `.env`.
- Company single sign-on (SSO) is not finished, and the app builder is an early version.
- Deployment is single-server; there is no Kubernetes or high-availability setup.
- The medical demo uses synthetic patients and has not been reviewed by a clinician. Do not use it for real care.

## Documentation

- [Project overview](Hephaestus/docs/PROJECT_OVERVIEW.md): features, scope and roadmap
- [Architecture (PDF)](Hephaestus_Architecture.pdf): how the parts fit together
- [Example use case (PDF)](Hephaestus_Test_UseCase.pdf): build a market intelligence desk step by step
- [Modules](Hephaestus/docs/MODULES.md) and [editions](Hephaestus/docs/EDITIONS.md)
- [Medical office demo](Hephaestus/demo/README.md)
- [Security notice](Hephaestus/SECURITY_NOTICE.md)

## License

No license has been added yet, so all rights are reserved by the copyright holder. The app carries Aavya branding.
