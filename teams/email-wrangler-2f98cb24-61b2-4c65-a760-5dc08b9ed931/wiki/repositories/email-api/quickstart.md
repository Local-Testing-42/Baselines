---
type: guide
title: Quickstart
description: Quickstart guide for running and configuring the CCAIS Email Platform API backend locally.
tags: [quickstart, guide, fastapi, setup]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-18T13:32:35.933Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.7.2", at: "2026-12-18T13:32:35.933Z" }
---

# Quickstart

Welcome to the **ccais-email-platform-api** Quickstart guide. This backend service powers the self-service email automation platform (Demo MVP) using FastAPI, running a config-driven flow engine in dry-run only mode [repo://README.md#L1-L8].

## Prerequisites

- Python 3.11+ [repo://README.md#L33]
- PostgreSQL database (or SQLite configured via `DATABASE_URL`) [repo://README.md#L48]
- Optional credentials for Microsoft Graph and Open WebUI / LiteLLM if testing live integrations (otherwise runs in demo mode with mock auth and seed templates) [repo://README.md#L55-L60].

## Installation & Local Setup

1. **Create and activate a virtual environment** [repo://README.md#L36-L37]:
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Configure environment variables** [repo://README.md#L40]:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` to set `DATABASE_URL` (e.g. `postgresql+psycopg://user:pass@localhost:5432/ccais` or SQLite file URL) along with any required `AZURE_*`, `GRAPH_*`, `OWUI_*`, or `LITELLM_*` keys.

3. **Run database migrations** [repo://README.md#L43]:
   ```bash
   alembic upgrade head
   ```

4. **Start the development server** [repo://README.md#L45]:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```

## Verifying the Service

- **Health Check**: Open `http://localhost:8000/api/health` to confirm configuration status (`graph_configured`, `owui_configured`, `litellm_configured`) [repo://README.md#L52-L53].
- **Interactive API Documentation**: Explore and test endpoints via Swagger UI at `http://localhost:8000/docs` [repo://README.md#L52].

## Key Endpoints Overview

- `POST /api/session/login`: Authenticate with `{email, role}` (`user` or `admin`) to receive a bearer token [repo://README.md#L66].
- `GET /api/session/whoami`: Return current session details [repo://README.md#L67].
- `GET /api/mailboxes`: List accessible mailboxes [repo://README.md#L68].
- `GET /api/mailboxes/me/preload`: Fetch inbox counts and folder tree via read-only Microsoft Graph [repo://README.md#L69].
- `GET /POST/PUT/DELETE /api/flows[/{id}]`: Manage config-driven automation flows [repo://README.md#L70].
- `GET /api/templates`: Fetch seed flow templates [repo://README.md#L71].
- `POST /api/runs/dry-run`: Execute a dry run for a given flow or document [repo://README.md#L72].
- `GET /api/runs`: Query execution run histories [repo://README.md#L73].
