---
weight: 1
title: "Local Development"
description: "Step-by-step local setup: required tools, HTTPS on localhost, service startup order, and common troubleshooting."
---

> [!NOTE]
> This page describes how to run Sisukas locally in a development setup. Sisukas consists of five independent services (frontend, backend, database, SISU wrapper, and filters API) that you'll run in separate terminals, allowing you to view logs clearly and restart individual components without stopping the others.

## Prerequisites

Verify you have all required tools installed before starting:

```bash
git --version
make --version
uv --version
node --version
docker --version
docker compose version
mkcert --version
```

If any command fails, install the missing tool:

| Tool | Installation |
|------|--------------|
| Git | [https://git-scm.com/](https://git-scm.com/) |
| GNU Make | macOS: comes with Xcode; Linux: `apt install make`; Windows: `choco install make` |
| uv | [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/) |
| Node.js (v22 recommended for the backend migration workflow) | [https://nodejs.org/](https://nodejs.org/) |
| Docker + Compose | [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) |
| mkcert | [https://github.com/FiloSottile/mkcert](https://github.com/FiloSottile/mkcert) |

> [!IMPORTANT]
> **mkcert is optional for frontend-only development.** Vite enables HTTPS when `localhost.pem` and `localhost-key.pem` exist and otherwise runs over HTTP. The checked-in auth configuration expects an HTTPS frontend URL, so generate certificates and use HTTPS when testing the complete authentication flow.

## Clone the Repository

```bash
git clone https://github.com/kctong529/sisukas.git
cd sisukas
```

## Initial Setup

Sisukas includes a Makefile that automates environment setup:

```bash
make setup
```

This command does the following:

1. Creates Python 3.12 virtual environments for `filters-api` and `sisu-wrapper`
2. Installs Python dependencies using `uv`
3. Installs Node.js dependencies via `npm ci`
4. Copies `.env.example` to `.env` in each service (only if `.env` doesn't already exist)
5. Attempts to generate localhost HTTPS certificates (`localhost.pem` and `localhost-key.pem`) if `mkcert` is installed; otherwise skips the step

**After setup completes**, verify that the HTTPS certificates were created:

```bash
ls frontend/course-browser/localhost*.pem
```

> [!TIP]
> You should see both `localhost.pem` and `localhost-key.pem`. If these files are missing, Vite can still run over HTTP. Install `mkcert` and run `make setup-certs` when you need the documented HTTPS auth setup.

### Troubleshooting Setup

- "mkcert: command not found" → Install mkcert and try again
- "npm ERR! ..." → Run `npm ci` manually in `backend/` and `frontend/course-browser/` to see the full error
- Permission errors on `make setup` → Check that your user can run Docker commands, or fix file permissions. Avoid running `make setup` as root unless you know why it’s required

## Running Sisukas

> [!IMPORTANT]
> You will typically use 4–5 terminal windows or tabs simultaneously. Each service runs independently, so you can restart one without stopping the others.

### What You Need vs What's Optional

| Service | Required? | Purpose |
|---------|-----------|---------|
| Frontend (Vite) | **Yes** | Web UI at `https://localhost:5173/` |
| Database (Postgres) | **Yes** | Stores plans, favourites, user accounts |
| Backend API | **Yes** | Provides authentication and interacts with the database |
| SISU Wrapper | Optional* | Enables study group information |
| Filters API | Optional* | Enables shareable filter URLs |

\* You can use Sisukas without these, but some features won't work.

| Service      | Port |
| ------------ | ---- |
| Frontend     | 5173 |
| Backend      | 3000 |
| Filters API  | 8000 |
| SISU Wrapper | 8001 |
| Postgres     | 5432 |

> [!TIP]
> If you only work on course discovery UI, you only need the frontend. Everything else is for sign-in and planning features.

### Terminal 1: Frontend (Course Browser)

The frontend is a Vite development server. It uses HTTPS when the local certificate files exist; otherwise it uses HTTP. The example backend `.env` uses `https://localhost:5173` for auth callback/frontend URLs.

```bash
cd frontend/course-browser
npm run dev
```

You'll see output like:

```bash
HTTPS server running...
> Local:     https://localhost:5173/
```

**Open the URL Vite actually prints (`https://localhost:5173/` with certificates, otherwise `http://localhost:5173/`).** Even without the backend running, you can browse and search courses, apply filters, inspect course metadata, and view basic schedules. You just won't be able to sign in, save Favourites, or create Plans until the backend is running.

> [!IMPORTANT]
> For the documented full-stack authentication setup, use HTTPS and keep the configured frontend origin consistent. HTTP is sufficient for frontend-only exploration.

### Terminal 2: Local Database (Postgres)

Use the **persistent PostgreSQL 17** service. From the repository root:

```bash
docker compose --profile local up -d postgres-dev
docker compose --profile local ps postgres-dev
```

The local database listens at `127.0.0.1:55432` on the host (`5432` inside the container), with database `sisukas_local` and user `sisukas_local_user`. The distinct `postgres17_dev_data` volume preserves data when the container stops. The older `postgres` service still uses PostgreSQL 16 on port 5432; do not start or migrate it for the documented new-contributor path.

> [!IMPORTANT]
> `make setup` copies `.env.example` files only if `.env` does not already exist. Check `backend/.env` and update existing values manually. Set `DATABASE_URL=postgresql://sisukas_local_user:local_dev_only@127.0.0.1:55432/sisukas_local?sslmode=disable`; keep the `DB_*` fields consistent. See [Environment Variables](../env/).

### Terminal 3: Backend (API + Authentication)

With the database running and `backend/.env` pointing to the local Compose service, apply the **version-controlled Drizzle migrations**:

```bash
cd backend
npm run db:migrate:local
```

Expect `PASS: canonical migrations applied to Compose-managed local PostgreSQL 17`. The command validates that the connection is to the configured Compose PostgreSQL 17 instance and records applied migrations in `drizzle.__drizzle_migrations`. Rerunning it applies only pending migrations; it does not wipe the database. `db:push` is deliberately disabled.

After local setup, **adding or changing database tables follows the [Database Migrations](../database-migrations/) guide**. Edit `backend/src/db/schema.ts` (from the repository root), generate a versioned SQL migration with `npm run db:generate` (from `backend/`), review the new file under `backend/drizzle/migrations/` and its `meta/` journal/snapshot, then run `npm run db:migrate:local`. For policies, triggers, grants and data backfills not represented in `schema.ts`, use `npm run db:generate:custom -- <name>` to add a reviewed SQL file to the same journal. Run `npm run db:check` (offline) and `npm run db:test:docker` (isolated PostgreSQL) before committing.

> [!WARNING]
> Do not create another standalone `backend/drizzle/sql/000N_*.sql` file for a new migration or manually update the migration journal. Test requires a separate reviewed operator workflow; Production remains blocked.

Then start the backend dev server:

```bash
npm run dev
```

Once running, you'll see:

```bash
> backend dev
Server running on http://localhost:3000
```

The backend logs authentication and API requests in real-time.

#### Local Authentication (Email Simulation)

In development, if `RESEND_API_KEY` is not set in `.env`, the backend prints a magic link to the terminal instead of emailing it:

```bash
[auth] RESEND_API_KEY missing/invalid; printing magic link instead of emailing.
[auth] Magic link for user@example.com: https://localhost:5173/auth/verify?token=eyJ...
```

**Copy this link and open it in your browser to complete login.** This works only over HTTPS.

> [!TIP]
> For testing with multiple accounts, use different email addresses (e.g., `alice@example.com`, `bob@example.com`). Each will generate a unique magic link.

### Terminal 4: SISU Wrapper (Study Groups & Schedules)

The SISU Wrapper fetches live study group and schedule data for course instances. Without it, you can still add courses to Favourites and Plans but won't see study group information.

```bash
cd sisu-wrapper
uv run fastapi dev api/main.py --port 8001
```

You'll see:

```bash
INFO   Uvicorn running on http://127.0.0.1:8001 (Press CTRL+C to quit)
```

Interactive API docs are available at `http://127.0.0.1:8001/docs` if you want to test endpoints manually.

> [!NOTE]
> This service is optional. If it's not running, the frontend will simply not display study group data.

### Terminal 5: Filters API (shareable filters)

The Filters API persists filter configurations so users can share URLs with custom course filters. Without it, filters work locally but can't be saved/shared via URL.

> [!TIP]
> Saved filters are not associated with user accounts; they are identified only by the generated URL.

```bash
cd filters-api
uv run fastapi dev main.py
```

You'll see:

```bash
INFO   Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

Interactive API docs: `http://127.0.0.1:8000/docs`

> [!NOTE]
> This service is optional. If it's not running, the frontend will show a warning when you try to save filters.

## Verifying Everything Works

Once all services are running, test the following:

1. **Frontend loads** — Navigate to `https://localhost:5173/` — you should see the course browser UI
2. **Sign in works** — Click "Sign in", enter any email, open the magic link from the backend terminal
3. **Courses display** — After signing in, you should see a list of courses, each with a heart icon by its side
4. **Add to Favourites** — Click a heart icon to add the course to Favourites (stored in the database)
5. **Create a Plan** — Create a new plan (or use Default) and add courses to it
6. **Study groups display** (if SISU Wrapper running) — Find a course with an active lecture and click on a course instance to see study group information (note: some courses like exams may not have study groups), and add to active plan
7. **LEGO View** — Switch to LEGO view to see course instances in active plan displayed as blocks
8. **Year Timeline** — Switch to Year Timeline view to see courses organized chronologically
9. **Save filters** (if Filters API running) — Create a filter, click "Share", and verify you get a shareable link

If any feature doesn't work, check the **Quick Checklist** below.

## Troubleshooting

### "Connection refused" or "Can't reach backend"
- Verify `npm run dev` is running in the `backend/` terminal
- Check that the backend printed `Server running on http://localhost:3000`
- Check for port conflicts: `lsof -i :3000` (macOS/Linux) or `netstat -ano | findstr :3000` (Windows)

### Sign-in hangs or shows "HTTPS error"
- Verify `localhost.pem` and `localhost-key.pem` exist in `frontend/course-browser/`
- Restart the frontend: `npm run dev` in the `frontend/course-browser/` terminal
- Check that the frontend is running over HTTPS (should show `https://` not `http://`)

### Database errors or "unable to connect to Postgres"
- From the repository root, check `docker compose --profile local ps postgres-dev` and the logs with `docker compose --profile local logs postgres-dev`.
- Check the host port: `lsof -i :55432` or `docker ps`. The local migration guard intentionally refuses a mismatched port mapping.
- Check that `backend/.env` has the documented `127.0.0.1:55432` settings, including `?sslmode=disable`; other environments must retain their own TLS policy.
- Restart without deleting data: `docker compose --profile local restart postgres-dev`, then `npm run db:migrate:local` from `backend/`.
- **Do not use `docker compose down -v` as a troubleshooting shortcut.** It removes persistent Compose volumes and can erase local work. For a database that contains application tables but lacks a migration journal, stop and investigate instead of bypassing the guard.

### Study groups don't load
- Verify SISU Wrapper is running: `uv run fastapi dev api/main.py --port 8001`
- Check the frontend console (press F12) for errors
- The backend logs may show "connection refused" if port 8001 isn't available

### Filters can't be saved
- Verify Filters API is running: `uv run fastapi dev main.py` in `filters-api/`
- Check for port conflicts: `lsof -i :8000`

## Quick Checklist

Copy this list and verify each item is running before concluding something is broken:

```markdown
Frontend:
- [ ] npm run dev in frontend/course-browser/
- [ ] Running at the URL printed by Vite (HTTPS when certificates are present)
- [ ] Certificates present if testing HTTPS authentication

Database:
- [ ] `docker compose --profile local up -d postgres-dev` from repository root
- [ ] PostgreSQL 17 on host `127.0.0.1:55432`; existing data preserved

Backend:
- [ ] `backend/.env` points to `sisukas_local` (including `?sslmode=disable`)
- [ ] `npm run db:migrate:local` completed successfully
- [ ] npm run dev in backend/
- [ ] Shows "Server running on http://localhost:3000"

SISU Wrapper (optional):
- [ ] uv run fastapi dev api/main.py --port 8001 in sisu-wrapper/
- [ ] Running on http://127.0.0.1:8001

Filters API (optional):
- [ ] uv run fastapi dev main.py in filters-api/
- [ ] Running on http://127.0.0.1:8000

Certificates:
- [ ] localhost.pem exists if using HTTPS
- [ ] localhost-key.pem exists if using HTTPS
```

If all items are checked and something still doesn't work, check the respective service's terminal output for error messages.

## Stopping Services

To stop development cleanly:

1. Press `Ctrl+C` in each terminal running a service
2. From the repository root, run `docker compose --profile local stop postgres-dev` to stop the database container without deleting the persistent volume

To resume development, restart services in the same order as above.

## Environment Variables

Each service reads configuration from a `.env` file (created by `make setup`). Common variables:

**Backend (`backend/.env`)**
- `RESEND_API_KEY` — Optional; if missing, magic links print to terminal instead
- `DATABASE_URL` — `postgresql://sisukas_local_user:local_dev_only@127.0.0.1:55432/sisukas_local?sslmode=disable` for the local Compose database; never use this local-only URI in Supabase deployments
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` — Keep consistent with the URL (`127.0.0.1`, `55432`, `sisukas_local`, `sisukas_local_user`, `local_dev_only`)

**SISU Wrapper (`sisu-wrapper/.env`)**
- Typically requires no changes for local development

**Filters API (`filters-api/.env`)**
- Typically requires no changes for local development

If you need to modify environment variables, edit the `.env` file in the respective directory and restart that service.

## Related documentation

- [Database Migrations](../database-migrations/) — Add a table or custom SQL, review the migration and deploy safely.
- [Database Operations](../database-operations/) — Inspect current database state and historical recovery evidence.
- [Environment Variables](../env/) — Full configuration inventory.
- [Makefile Reference](../makefile/) — Supported setup targets.
- [System Overview](../../system-overview/) — Service responsibilities.
