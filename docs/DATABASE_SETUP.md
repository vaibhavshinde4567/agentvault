# AgentVault — Database & Supabase Setup Guide

## Runtime database

The primary port-3000 application uses local SQLite (`node:sqlite`) by default, with its database at `data/agentvault.db`. This is independent of the optional Supabase integration and the separate Python reference API.

## Supabase credentials

Use a Supabase project that you control. Configure the project URL, anon/public key, server-side service-role key, and database connection string in your local `.env` or deployment secret manager. Start from `.env.example` and fill values locally; do not commit credentials.

Never place service-role keys or database connection strings in `VITE_*` variables, frontend code, browser storage, issues, or screenshots. Treat the service-role key and database URL as secrets. If a real credential was exposed, revoke or rotate it immediately; deleting it from the current file does not remove it from Git history.

## Apply migrations

Apply the migrations in order using the Supabase SQL Editor or `psql`:

```bash
psql "$SUPABASE_DB_URL" -f supabase/migrations/0001_agentvault_schema_and_rls.sql
psql "$SUPABASE_DB_URL" -f supabase/migrations/0002_auth_rbac_mfa_rls.sql
psql "$SUPABASE_DB_URL" -f supabase/migrations/0003_sentinel_2_schema_and_rls.sql
```

Use the exact connection string and SSL/pooler settings provided by your Supabase project. Review each migration and ensure you have a recoverable backup before applying it to a database with existing data.

## Verify connection status

Restart AgentVault after changing environment variables. Check the application's Settings view and these endpoints:

- `http://localhost:3000/health`
- `http://localhost:3000/v1/system/health`

The local SQLite database remains the default. Do not assume Supabase is active until the application reports it connected.

## Python reference API

`services/api/` is a separate reference service. Configure its `AGENTVAULT_DATABASE_URL` with a PostgreSQL URL you control. It is not the database runtime used by the primary React/Express application. Review the Python service's implementation and migration support before using it beyond local development.
