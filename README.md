# AgentForge (Hephaestus)

**Build AI agents and automated workflows without writing code, then run them safely inside a company.**

AgentForge is a platform where people describe a job in plain English ("every Monday at 9 AM, summarise last
week's sales and post it to Slack") or build it on a visual canvas from blocks. A workflow can read company data,
use AI models, call other apps, stop for a human to approve, and then act. Every run is recorded with its steps,
its cost and who approved what.

The source lives in [`Hephaestus/`](Hephaestus/). Hephaestus is also the name of the built-in AI assistant that
drafts workflows for you.

---

## Contents

- [Products](#products)
- [Features](#features)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Running tests](#running-tests)
- [Deployment](#deployment)
- [Demos](#demos)
- [Current limitations](#current-limitations)
- [Documentation](#documentation)
- [Security](#security)

---

## Products

One codebase ships as three products. Each deployment includes only the products it is licensed for. A product
that is off has no menu, no page, and its API routes answer 404.

| Product | For whom | What they get |
|---|---|---|
| **Agentic AI platform** | People who build agents | Canvas editor, AI assistant, blocks, integrations, company data |
| **Agentic OS** | People who run and govern agents | Runs, approvals, usage and cost, quotas, registry, fleet, kill switch, audit |
| **App builder** | People who build simple business apps | Pages, blocks and published apps on top of agents (v1, early) |

You choose them with `AGENTFORGE_EDITION` (`full`, `agent-platform`, `agentic-os`, `platform-and-os`,
`app-builder`). See [`docs/EDITIONS.md`](Hephaestus/docs/EDITIONS.md).

## Features

### Build
- **Visual canvas** (React Flow): drag and connect blocks, test one step or the whole workflow, save a version
  every time, publish when it's ready.
- **AI assistant (Hephaestus)** builds or changes a workflow from plain English and fixes its own common mistakes.
  It never writes SQL.
- **63 block types** in five groups: triggers (manual, schedule, chat, webhook), AI (agent with tools, LLM chat,
  classify and route, draft messages, read document, summarise with sources), data (company database, business
  objects, knowledge, governed record updates, FHIR health records, MCP tools…), flow control (human approval,
  IF, switch, merge, wait), and integrations.
- **Skills** (shared `SKILL.md` instructions) and **role templates**.

### Integrations
27 services, plus a generic HTTP Request block:

| Area | Services |
|---|---|
| Communication | Slack, Discord |
| Email | Gmail, Resend |
| Productivity | Google Drive, Google Sheets, Notion, Airtable, Asana, ClickUp, Linear, Monday, Typeform |
| Developer | GitHub, GitLab, Vercel, Sentry, Cloudflare (read-only) |
| Sales & marketing | HubSpot, Webflow, Brandfetch |
| Payments | Stripe (read-only) |
| Search | Tavily, Serper, Exa, Firecrawl, Wikipedia |

Keys are stored encrypted in a credential vault. "Sign in with…" OAuth is available for Google, GitHub, Slack,
Microsoft and LinkedIn.

### Company data
- **Read-only** database connections (PostgreSQL, MySQL, SQL Server style), including through an SSH bastion.
- Schema discovery done by code, not AI, plus a **data dictionary** and an **ontology** of business objects, so
  agents ask for objects by name instead of writing queries.
- **Masking** of personal fields. **Governed writes** show a before → after preview and apply only after approval.
- **Knowledge bases** with reviewed pages and document search with citations. Embeddings are computed locally.

### Run
- **Durable execution** on Temporal: retries, waits, sub-agents, and approvals that can pause a run for days.
- Triggers: schedules, webhooks, chat and manual runs.
- A tasks inbox, an approvals page, conversation memory, and a public "Try" page for each agent.
- **MCP server**: Claude Desktop, claude.ai, Claude Code or Cursor can connect to a workspace over OAuth and
  use its tools.

### Govern (Agentic OS)
- Usage and cost per run, agent and model. Quotas per workspace.
- Agent registry with agent cards, a fleet view and a **kill switch**.
- Hash-chained **audit log**, audit export, and a HIPAA-style access report.
- Data retention, account deletion (GDPR), secret-rotation reminders, and startup checks that refuse unsafe
  production settings.

### Security & access
- Workspaces, members, invitations, roles and a permission catalog (`module.feature.action`).
- Two-step sign-in (TOTP and recovery codes), email verification, password reset.
- A sensitive-data guard: personal, health or financial data is only sent to AI providers covered by a
  BAA, DPA or DPDP agreement.
- Text from emails, records and web pages is handled as data, never as instructions (prompt-injection defence).

## Architecture

```
            ┌──────────────────────────┐
 Browser ──▶│  apps/web  (Next.js 15)  │  editor, assistant chat, all pages
            └────────────┬─────────────┘
                         │ REST
            ┌────────────▼─────────────┐        ┌──────────────┐
            │  apps/api  (FastAPI)     │───────▶│ PostgreSQL   │
            │  accounts, graphs, vault,│        │ Redis        │
            │  triggers, governance    │        │ HelixDB (opt)│
            └────────────┬─────────────┘        └──────────────┘
                         │ start workflow
            ┌────────────▼─────────────┐
            │  Temporal                │
            └────────────┬─────────────┘
                         │
            ┌────────────▼─────────────┐
            │  apps/worker (Python)    │──▶ LLMs, integrations, MCP, FHIR
            └──────────────────────────┘

  apps/core: shared, dependency-free logic used by the API and the worker
```

| Part | Technology | Job |
|---|---|---|
| `apps/web` | Next.js 15, React 19, React Flow, TypeScript | UI: canvas editor, assistant, admin and operate pages |
| `apps/api` | FastAPI, SQLAlchemy, Alembic | Accounts, workflows, data sources, vault, triggers, governance |
| `apps/worker` | Temporal Python SDK | Runs workflows step by step, calls models and services |
| `apps/core` | Pure Python, no I/O | Block registry, compiler, expressions, connectors, masking, consent, FHIR |
| `infra` | Docker Compose, Caddy | PostgreSQL, Redis, Temporal, optional HelixDB, HTTPS front door |

AI models are reached through an OpenAI-compatible gateway: Groq by default, or OpenAI, Anthropic Claude, or
local vLLM / Ollama servers.

## Repository layout

```
agentforge/
├── README.md                     ← you are here
├── Hephaestus_Architecture.pdf   architecture write-up
├── Hephaestus_Test_UseCase.pdf   test use case
└── Hephaestus/
    ├── apps/
    │   ├── api/      FastAPI service, Alembic migrations, tests
    │   ├── core/     shared domain logic (agentforge_core)
    │   ├── web/      Next.js front end
    │   └── worker/   Temporal worker
    ├── demo/         synthetic medical-office demo, FHIR simulator, LLM stub
    ├── docs/         overview, modules, editions, deployment, use cases
    ├── infra/        docker-compose (dev and prod), Caddyfile, backups
    ├── tests/        synthetic demo databases (clinic, finance, Nimbus) with answer keys
    ├── dev.sh        one-command local start (macOS / Linux)
    └── .env.example  configuration template
```

## Getting started

### Prerequisites
- [Docker](https://www.docker.com/) with Docker Compose
- Python 3.12 and [uv](https://docs.astral.sh/uv/)
- Node.js 22 and npm
- An API key for an LLM provider (Groq, OpenAI-compatible, or Anthropic)

### 1. Clone and configure

```bash
git clone https://github.com/jeorgeiiii/agentforge.git
cd agentforge/Hephaestus
cp .env.example .env
```

Fill in `.env`. At minimum, set an LLM key (`GROQ_API_KEY`, `HEPHAESTUS_API_*` or `ANTHROPIC_API_KEY`),
`INTERNAL_API_TOKEN`, and `CREDENTIALS_MASTER_KEY`. To generate the master key:

```bash
python -c "import os,base64;print(base64.urlsafe_b64encode(os.urandom(32)).decode())"
```

### 2a. Run everything in Docker

```bash
docker compose -f infra/docker-compose.yml up --build
```

Optional profiles: `--profile mail` starts a Mailpit test inbox, and `--profile graph` starts HelixDB.

### 2b. Or run the apps natively (for development)

On macOS or Linux, one command starts the Docker services plus the API, worker and web app:

```bash
./dev.sh          # start; Ctrl+C stops the apps
./dev.sh stop     # also stop the Docker services (data is kept)
./dev.sh logs     # follow the logs
```

On Windows, or to start each part yourself:

```bash
docker compose -f infra/docker-compose.yml up -d postgres redis temporal

cd apps/api    && uv sync && uv run uvicorn app.main:app --reload --port 8000
cd apps/worker && uv sync && uv run python main.py
cd apps/web    && npm ci  && npm run dev
```

> On Windows, set `AGENTFORGE_API_URL` to `127.0.0.1` rather than `localhost`. If the project sits in OneDrive
> and the web build breaks, delete `apps/web/.next`.

### 3. Open it

| Service | URL |
|---|---|
| Web app | http://localhost:3000 |
| API docs (OpenAPI) | http://localhost:8000/docs |
| Temporal UI | http://localhost:8233 |
| Mailpit (with `--profile mail`) | http://localhost:8025 |

## Configuration

Every setting is documented in [`.env.example`](Hephaestus/.env.example). The main groups:

| Group | Key variables |
|---|---|
| Core services | `DATABASE_URL`, `TEMPORAL_ADDRESS`, `REDIS_URL`, `CORS_ORIGINS`, `NEXT_PUBLIC_API_URL` |
| LLM provider | `HEPHAESTUS_API_URL` / `_KEY` / `_MODEL`, `GROQ_API_KEY`, `ANTHROPIC_API_KEY`, `LLM_ALLOWED_HOSTS` |
| Auth & security | `AUTH_REQUIRED`, `INTERNAL_API_TOKEN`, `CREDENTIALS_MASTER_KEY`, `TRUSTED_PROXIES` |
| Editions | `AGENTFORGE_EDITION`, `AGENTFORGE_MODULES`, `AGENTFORGE_SUPERADMIN_EMAILS` |
| Accounts | `SIGNUP_ALLOWED_DOMAINS`, `ALLOWED_EMAIL_DOMAINS`, `EMAIL_VERIFICATION_REQUIRED`, `PASSWORD_MIN_LENGTH` |
| OAuth sign-in | `OAUTH_{GOOGLE,GITHUB,SLACK,MICROSOFT,LINKEDIN}_CLIENT_ID` / `_SECRET` |
| Email | `MAIL_BACKEND`, `MAIL_FROM`, `SMTP_*` |

## Running tests

```bash
cd Hephaestus/apps/core   && uv run --with pytest --with jinja2 pytest -q
cd Hephaestus/apps/api    && uv sync --extra dev && uv run pytest -q
cd Hephaestus/apps/worker && uv run --with pytest --with pytest-asyncio pytest -q   # downloads the Temporal test server once
cd Hephaestus/apps/web    && npm ci && npm run build
```

The suite has roughly 280 core, 637 API and 125 worker tests. The CI workflow in
[`.github/workflows/ci.yml`](Hephaestus/.github/workflows/ci.yml) runs them, plus the web build and a gitleaks
secret scan.

## Deployment

A single-server production setup (Ubuntu, Docker Compose, Caddy for HTTPS) is described step by step in
[`docs/DEPLOY.md`](Hephaestus/docs/DEPLOY.md):

```bash
cd infra
cp production.env.example production.env   # fill in every secret
docker compose -f docker-compose.prod.yml --env-file production.env --profile graph up -d --build
```

Only Caddy publishes public ports (80/443). The API and web app listen on 127.0.0.1, and the data services publish
no ports at all.

## Demos

- **Virtual medical office**: eight agents running over a synthetic EHR, with a FHIR simulator. All patients are
  invented. See [`demo/README.md`](Hephaestus/demo/README.md).
- **Test databases** with answer keys: a clinic, a logistics company's finance books, and a pharma distributor
  (Nimbus). See [`tests/`](Hephaestus/tests/).

## Current limitations

- Only OpenAI-compatible model providers are supported, and there are no per-agent budgets yet.
- The assistant drafts at most 8 blocks per request, so larger workflows are built in steps.
- No block yet produces PDF, Word or Google Docs files. Reports come out as Markdown or Google Sheets rows.
- Integrations expose only the actions listed for each service. For anything else, use the HTTP Request block.
- SSO stops at domain verification. Deployment is single-server only, with no Helm, HA or air-gapped profile yet.
- The medical demo uses synthetic data and has not been reviewed by a clinician.

See [`docs/PROJECT_OVERVIEW.md`](Hephaestus/docs/PROJECT_OVERVIEW.md) for the full scope and the roadmap.

## Documentation

| Document | What it covers |
|---|---|
| [`PROJECT_OVERVIEW.md`](Hephaestus/docs/PROJECT_OVERVIEW.md) | What the platform is, its features, scope and roadmap |
| [`MODULES.md`](Hephaestus/docs/MODULES.md) | The 13 platform modules, their status and build order |
| [`EDITIONS.md`](Hephaestus/docs/EDITIONS.md) | Products, editions, super admin and how they are enforced |
| [`DEPLOY.md`](Hephaestus/docs/DEPLOY.md) | Single-server production deployment |
| [`USECASE_MEDICAL.md`](Hephaestus/docs/USECASE_MEDICAL.md) | The first use case: a medical office |
| [`apps/api/README.md`](Hephaestus/apps/api/README.md) | API service notes and the graph definition format |
| [`SECURITY_NOTICE.md`](Hephaestus/SECURITY_NOTICE.md) | Secrets that must be rotated |

## Security

- Never commit a real `.env`. Use `.env.example` as the template. A gitleaks config is included.
- Read [`SECURITY_NOTICE.md`](Hephaestus/SECURITY_NOTICE.md) before deploying.
- Report vulnerabilities privately to the maintainers rather than opening a public issue.
