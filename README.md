# AgentVault

**Trust Every Agent. Control Every Action.**

AgentVault is a prototype runtime security and governance layer for autonomous AI agents. It places backend-enforced identity, scope, policy, approval, and audit checks between agents and protected tools, data, and simulated actions.

> A protected action must pass through the AgentVault Runtime Security Gateway before it can execute.

## Contents

- [Why AgentVault](#why-agentvault)
- [Core capabilities](#core-capabilities)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Environment configuration](#environment-configuration)
- [Run checks](#run-checks)
- [Using the demo](#using-the-demo)
- [Optional Supabase setup](#optional-supabase-setup)
- [Optional Python reference API](#optional-python-reference-api)
- [Repository layout](#repository-layout)
- [Security notes and limitations](#security-notes-and-limitations)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Why AgentVault

Autonomous agents can invoke tools, access resources, delegate tasks, and initiate transactions. Broad credentials and missing enforcement can lead to unauthorized access, privilege escalation, data exposure, or excessive spending.

AgentVault demonstrates a backend-enforced checkpoint between an agent and protected tool actions. A language model may propose or explain an action, but it does not make the authorization decision. Backend checks evaluate identity, policy, scope, transaction constraints, approval state, and revocation status.

## Core capabilities

- **Agent identity and credentials** — register agents, issue credentials, exchange them for scoped tokens, rotate credentials, and revoke access.
- **Default-deny policy engine** — reject actions when rules are missing or ambiguous; explicit deny rules take precedence over allow rules.
- **Runtime gateway** — route protected REST, orchestrated, and MCP tool calls through a shared enforcement path.
- **Bounded delegation** — constrain child agent authority by parent scope, delegated scope, task scope, depth, and expiry.
- **Transaction safeguards** — demonstrate server-side amount checks, budget controls, idempotency, and payload-bound approvals using simulated transactions.
- **Human approval workflow** — require explicit approval for sensitive operations and revalidate requests before execution.
- **Emergency revocation** — revoke an agent and invalidate dependent delegated authority.
- **Audit and monitoring** — record security decisions and execution outcomes; hash chaining provides tamper evidence.
- **Sentinel 2.0 investigator** — run a bounded observe–plan–select–execute–replan workflow using allow-listed tools. Optional Gemini reasoning cannot override a gateway denial.
- **Policy simulator and Demo Center** — preview policy/delegation effects and explore synthetic security investigation scenarios.

## Architecture

This repository contains two backend tracks:

1. **Primary local application** — React + TypeScript console served by an Express + TypeScript server. Local runtime persistence uses Node.js `node:sqlite`.
2. **Python reference API** — separate FastAPI + SQLAlchemy code under `services/api/`, intended as a reference and not required for the primary application.

A protected request follows this general path:

```text
Agent / Client
     |
     v
Agent identity and credential validation
     |
     v
Runtime Security Gateway
     |
     v
Deterministic policy, scope, and risk checks
     |
     +------> DENY / BLOCKED ----------------------> Audit event
     |
     +------> APPROVAL_REQUIRED --> Human review --> Revalidation
     |
     v
Allow-listed tool adapter / simulated action
     |
     v
Execution result + audit event
```

The gateway and backend enforcement are the prototype's intended security boundary. The dashboard is a control and visibility layer, not a substitute for server-side enforcement.

## Quick start

The primary Node.js application runs locally without Supabase, Gemini, Olostep, PostgreSQL, or the Python reference API.

### Prerequisites

- Git
- Node.js 22 or later (Node 22 LTS recommended; the runtime uses built-in `node:sqlite`)
- npm

Check your versions:

```bash
node --version
npm --version
```

### 1. Clone the repository

```bash
git clone https://github.com/vaibhavshinde4567/agentvault.git
cd agentvault
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create a local environment file

macOS / Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Set a stable, random `AGENTVAULT_JWT_SECRET` in `.env`. Generate a value locally:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Keep `.env` private. Do not commit it, put secrets in frontend code, or share them in screenshots, issues, or chat messages. The other integrations in `.env.example` are optional.

### 4. Start the application

```bash
npm run dev
```

Open <http://localhost:3000>. The Express server serves the React application and API from the same origin. On first startup, the application creates its SQLite database at `data/agentvault.db` by default; `data/` and database files are ignored by Git.

To stop the server, press **Ctrl+C** in the terminal running it.

### Production build

```bash
npm run build
NODE_ENV=production npm start
```

The server defaults to port `3000`; set `PORT` to change it. Check the health endpoint at <http://localhost:3000/health>.

## Environment configuration

Configure only integrations you intend to use. `.env.example` contains blank values and safe local defaults; it does not contain production credentials.

| Variable | Required for local launch? | Purpose |
| --- | --- | --- |
| `PORT` | No | HTTP port; defaults to `3000`. |
| `APP_URL` | No | Public application URL used by configured sign-in/callback flows. |
| `AGENTVAULT_JWT_SECRET` | Strongly recommended | Server-side signing and secret-protection key. Use a random value of at least 32 characters and keep it stable between restarts. |
| `AGENTVAULT_SQLITE_PATH` | No | Local SQLite database path; defaults to `./data/agentvault.db`. |
| `GEMINI_API_KEY` | No | Optional server-side Gemini planning/summarization adapter; model output is not authorization authority. |
| `OLOSTEP_API_KEY` | No | Optional bounded, read-only public web search/scrape connector. Treat retrieved content as untrusted. |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | No | Optional Supabase project URL and public client key. |
| `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_DB_URL` | No | Optional server-only Supabase credentials/database connection. Never expose these to a browser. |
| `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET` | No | Optional Google OAuth configuration. |
| `GITHUB_OAUTH_CLIENT_ID`, `GITHUB_OAUTH_CLIENT_SECRET` | No | Optional GitHub OAuth configuration. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | No | Optional SMTP email delivery configuration. |
| `RESEND_API_KEY` | No | Optional Resend email delivery configuration. |
| `FREE_SMS_WEBHOOK_URL`, `FREE_SMS_WEBHOOK_TOKEN`, `TEXTBELT_API_KEY` | No | Optional SMS delivery integrations. |
| `VITE_WALKTHROUGH_VIDEO_URL` | No | Optional public walkthrough video URL. `VITE_*` values are shipped to the browser and must never contain secrets. |
| `AGENTVAULT_DATABASE_URL` | No | Optional PostgreSQL URL for the separate Python reference API. |

Sensitive values—including service-role keys, database URLs, OAuth client secrets, SMTP passwords, SMS tokens, Gemini keys, and Olostep keys—must stay server-side. If a credential was ever committed or shared, remove it from active use and rotate/revoke it; deleting it from the latest file does not erase Git history.

### Optional integrations

- **Gemini:** set `GEMINI_API_KEY` to enable the optional model adapter. Deterministic backend checks remain authoritative.
- **Olostep:** set `OLOSTEP_API_KEY` to enable the bounded public web connector.
- **Supabase:** configure the server-side variables and apply the migrations below. Verify the connection status in the application; adding credentials alone does not establish a working connection.
- **Email, SMS, and OAuth:** configure provider credentials and callback URLs both in AgentVault and the provider dashboard. These integrations are not needed for the local demo.

## Run checks

Run from the repository root:

```bash
npm run lint   # TypeScript type check
npm test       # Test files configured by the package.json test script
npm run build  # Production frontend bundle
```

`npm test` executes the test files listed in `package.json`; it is not evidence that every test file or external integration has been run. The CI workflow also runs the Python reference policy tests and compile check.

## Using the demo

At <http://localhost:3000>:

1. Explore the dashboard and Agent Management views.
2. Open the Demo Center or guided demo experience.
3. Launch a guided security demo or use the Live Security Lab scenarios.
4. Review the gateway decision, reason, request lifecycle, and audit evidence.
5. Review the Audit Centre and use its verification controls where available.

The demo uses synthetic agents, catalogue data, personal-data fixtures, and simulated transactions. Do not connect real payment credentials, customer data, or production systems.

## Optional Supabase setup

The primary local application uses SQLite by default; Supabase is optional. Configure the Supabase values in `.env` using credentials for a project you control. Keep the service-role key and database connection string server-side and out of version control.

Apply the migrations in order using the Supabase SQL Editor or `psql`:

```bash
psql "$SUPABASE_DB_URL" -f supabase/migrations/0001_agentvault_schema_and_rls.sql
psql "$SUPABASE_DB_URL" -f supabase/migrations/0002_auth_rbac_mfa_rls.sql
psql "$SUPABASE_DB_URL" -f supabase/migrations/0003_sentinel_2_schema_and_rls.sql
```

Restart AgentVault after changing environment variables. Check <http://localhost:3000/health>, <http://localhost:3000/v1/system/health>, and the application's Settings view. Do not assume Supabase is active until the application reports it connected. See [Database setup](docs/DATABASE_SETUP.md) for additional notes.

## Optional Python reference API

`services/api/` is separate from the primary React/Express application and is not required for the port-3000 UI. Its current `app/main.py` is a small reference gateway entry point, not a feature-equivalent replacement for the Node.js runtime.

Prerequisites: Python 3.12 or later and a PostgreSQL-compatible database you manage.

```bash
cd services/api
python -m venv .venv
```

Activate the virtual environment:

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies and configure the service using your own database URL and a random secret:

```bash
pip install -r requirements.txt
```

macOS / Linux:

```bash
export AGENTVAULT_DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:5432/DATABASE"
export AGENTVAULT_JWT_SECRET="YOUR_LONG_RANDOM_SECRET"
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Windows PowerShell:

```powershell
$env:AGENTVAULT_DATABASE_URL = "postgresql+psycopg://USER:PASSWORD@HOST:5432/DATABASE"
$env:AGENTVAULT_JWT_SECRET = "YOUR_LONG_RANDOM_SECRET"
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Local URLs: <http://localhost:8000/health> and <http://localhost:8000/docs>. This service is a reference implementation; review its code and database setup before using it beyond local development.

## Repository layout

```text
.
├── .github/workflows/       # GitHub Actions CI
├── docs/                    # Architecture, API, security, demo, and test documentation
├── infra/                   # Infrastructure reference configuration
├── public/                  # Static assets
├── server.ts                # Primary Express entry point
├── server/                  # Runtime API, gateway, policy, database, and services
├── services/api/            # Separate Python FastAPI reference service
├── src/                     # React + TypeScript console
├── supabase/migrations/     # PostgreSQL schema and RLS migrations
├── tests/                   # Node.js unit and security tests
├── .env.example             # Safe environment-variable template
└── package.json             # Dependencies and scripts
```

## Security notes and limitations

AgentVault is a hackathon and GitHub review prototype. It demonstrates application-layer controls; it is not a certified enterprise IAM platform, hardware security module, or formal security boundary. Do not deploy it as the sole protection for production systems without an independent security review and additional hardening.

- Use only synthetic or non-sensitive data while evaluating the demo.
- Purchases, payments, carts, and personal-data examples are simulated. Do not connect real bank accounts, payment cards, or customer data.
- Do not give agents unrestricted shell, filesystem, browser, or network access. Register and allow-list tools deliberately.
- Never commit `.env`, tokens, API keys, service-role keys, private keys, or database passwords.
- Keep model providers and retrieved web content outside the authorization trust boundary. LLM output must never override a deterministic deny decision.
- Hash-chain verification provides tamper evidence; it is not HSM-backed or absolutely immutable storage.
- Review [SECURITY.md](docs/SECURITY.md), [THREAT_MODEL.md](docs/THREAT_MODEL.md), and [LIMITATIONS.md](docs/LIMITATIONS.md) before exposing an instance to other users.
- `infra/docker-compose.yml` is a reference configuration, not a verified one-command setup in this repository snapshot. Review it before use; the Python service directory does not currently include a Dockerfile.

## Troubleshooting

### Port 3000 is already in use

Stop the other process using port 3000, or set `PORT` to another port before starting the server.

### Node cannot find the SQLite module

Check `node --version` and use Node.js 22 or later. Reinstall dependencies if needed:

```bash
npm install
```

### Sign-in or agent tokens stop working after a restart

Set a stable `AGENTVAULT_JWT_SECRET` in `.env` and use the same value between restarts. Changing the signing secret can invalidate existing tokens and prevent protected stored values from being decrypted.

### Supabase shows credentials missing or unavailable

Check the server-side environment values, restart the server, verify the project URL and database connection string, and confirm the SQL migrations have been applied. Do not paste secrets into bug reports.

### Optional Gemini or web connector features are unavailable

Check the relevant API key and provider access/quota. The core local demo should still run without these optional connectors.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — system architecture and execution flow
- [API](docs/API.md) — REST and MCP API reference
- [Agent specification](docs/AGENT_SPEC.md) — agent behavior and boundaries
- [Data model](docs/DATA_MODEL.md) — data model
- [Database setup](docs/DATABASE_SETUP.md) — database and Supabase notes
- [Security](docs/SECURITY.md) — security invariants and responsible disclosure
- [Threat model](docs/THREAT_MODEL.md) — threats and mitigations
- [Tool registry](docs/TOOL_REGISTRY.md) — registered tools and boundaries
- [Test matrix](docs/TEST_MATRIX.md) and [test results](docs/TEST_RESULTS.md) — test scenarios and recorded results
- [Demo script](docs/DEMO_SCRIPT.md) — guided demonstration flow
- [Limitations](docs/LIMITATIONS.md) — known limitations and scope boundaries

## Contributing

Contributions, bug reports, and security feedback are welcome. Before opening an issue or pull request:

- Read the architecture and security documentation.
- Keep changes within the existing security boundaries.
- Add or update tests for behavior changes.
- Never include credentials, private user data, or production secrets in commits or issue attachments.
- For vulnerabilities, follow the private reporting guidance in [SECURITY.md](docs/SECURITY.md) rather than posting exploit details publicly.

## License

See [LICENSE](LICENSE) for the license that applies to this repository.
