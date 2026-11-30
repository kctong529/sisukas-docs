---
weight: 6
title: "Database Operations"
description: "Inspect, compare, and troubleshoot Sisukas PostgreSQL environments, RLS, and migration history."
---

> [!IMPORTANT]
> These procedures distinguish **read-only inspection** from database changes. Always identify the Supabase project before running SQL, and never run RLS integration tests against production: the harness creates and deletes users and data. Existing databases were partly provisioned outside a complete version-controlled migration history. `db:push` and generic `db:migrate` remain disabled on shared databases; use only the separately gated Test operator workflow and keep Production migrations blocked until reconciliation.

This page describes the backend PostgreSQL operational state established during the [#135 investigation](https://github.com/kctong529/sisukas/issues/135) in November 2026 and the commands for checking it again. It is an **incident baseline**, not a claim that database provisioning or migrations are fully automated. For access-control reasoning, see [Row-Level Security](../../securities/row-level-security-testing/); for service configuration, see [Environment Variables](../env/).

## Permanent migration runbook (authoritative)

The following routine contributor and operator instructions live here in the **documentation suite**. Backend Markdown files are limited to short pointers and a quickstart.

#### Authoring and operator procedures

> Current scope (2026-11-30): Test adopted the immutable `0000`/`0001` history; Production still has a historical journal and **is not authorized for routine migration execution**. This document replaces historical #197 recovery steps for day-to-day changes. A Test-only operator command is provided; Production commands intentionally refuse.

### Roles and source of truth

- `src/db/schema.ts`: Drizzle-managed tables/columns/indexes.
- `drizzle/migrations/*.sql`, `meta/_journal.json`, snapshots: **one ordered history**. Never rewrite a migration already applied to Test or Production.
- `drizzle/migrations/baseline-manifest.json`: pins only the first two recovered migrations forever; later migrations are append-only and do **not** belong in this immutable manifest.
- `drizzle/sql/`: historical standalone scripts; do not extend or rerun them as a parallel new-migration history.
- `scripts/migration_recovery/`: one-time recovery procedures, not routine deployment.

### Example 1: Add a table

From the repository root:

```bash
# Start isolated local PG17
docker compose --profile local up -d postgres-dev
cd backend
npm ci
# Edit src/db/schema.ts to declare the new table and indexes.
npm run db:generate
# Review drizzle/migrations/000N_*.sql and meta/_journal.json and snapshot.
npm run db:migrate:local
npm run db:check
npm run db:test:docker
npm run db:smoke:local  # while backend dev server is running
```

Commit the **schema TypeScript, SQL, journal, snapshot and regression tests together**. The first new migration after `0001_provider_identity` will be `0002_...`. Generation automatically prefixes new SQL with `SET search_path TO public;` followed by a Drizzle statement breakpoint; do not remove it. The recovered baseline clears the session `search_path`, and later unqualified `pgTable()` DDL otherwise fails on fresh databases. Do not edit the first two migrations, reset timestamps, or manually add journal entries. When branch histories conflict, rebase and regenerate the *unapplied* migration rather than merging competing journal entries.

When a schema modification is incompatible with the running version, use expand-and-contract: add nullable/backward-compatible structures, deploy and backfill safely, then remove old structures in a separate reviewed migration. Consider locking, transaction duration, load, rollback and data retention.

### Example 2: Custom RLS policy, trigger, or grants

Use the official Drizzle Kit custom migration path (not a new file under `drizzle/sql/`):

```bash
cd backend
npm run db:generate:custom -- policy_course_notes
# Edit the generated drizzle/migrations/000N_*.sql.
# Write explicit CREATE/ALTER POLICY, GRANT/REVOKE or trigger SQL.
npm run db:migrate:local
npm run db:check
npm run db:test:docker
```

See [Drizzle custom migrations](https://orm.drizzle.team/docs/kit-custom-migrations). Generated custom SQL must have a separate reviewed security/invariant test. Include idempotence, failure, least privilege and authorization scenarios where appropriate. SQL that changes schema objects already modeled by Drizzle must be kept synchronized with `schema.ts` to avoid generation drift. Never manually rewrite the migration journal or deploy untracked SQL.

### Example 3: Change an existing column

If `course_notes.text` must become NOT NULL, do **not** immediately make a destructive alteration. First add a compatible column/default or optional field, backfill in a separately reviewed migration, check row counts and failures, and then add the constraint after code has been updated. Test older and newer backend versions against the transitional schema. Explicitly document any irreversible data loss.

### Operator-controlled Test deployment (not automatic CI/CD)

**Prerequisites:** reviewed code and migration SQL, successful disposable upgrade simulation, a fresh and usable Test recovery point, independently verified Supabase Test project reference/endpoint/IP/role, no competing DDL, approved change window, and a reviewed SQL checksum. The live Test journal must contain the immutable `0000` and `0001` markers. This command rejects unknown histories, multiple pending migrations, insecure TLS and inconsistent targets.

Use a **direct or session-pooler** PostgreSQL connection on port 5432, not transaction pooling. All variables below must be supplied from independently trusted Test project settings; the connection must not be a Production URL. Never paste credentials into tickets or public logs.

```bash
cd backend
# Supply TEST_DATABASE_URL from a secure local environment; never echo it.
# Set these after confirming the Test project in the Supabase dashboard:
export SISUKAS_EXPECTED_TEST_HOST='<verified Test connection hostname>'
export SISUKAS_EXPECTED_TEST_PROJECT_REF='<verified Test project reference>'
export SISUKAS_EXPECTED_TEST_SERVER='<host(inet_server_addr()) without /128>'
export SISUKAS_DB_TLS_CA_FILE='<local trusted Supabase root CA PEM path>'

# Read-only plan: lists pending journal entries and SQL hashes.
npm run db:preflight:test
npm run db:migrate:test:dry-run
```

`dry-run` here means **read-only migration planning, not execution with rollback**. For risky DDL, rehearse separately against a restored copy. Review the exact SQL file and check that **one and only one** migration is pending. Reconcile any unexpected journal record offline; do not force the tool.

After an independent approval specific to that migration:

```bash
# Replace with the planned migration tag, checksum, and a real private Test backup checksum.
TAG='0002_example_change'
export SISUKAS_TEST_REVIEWED_SQL_SHA256="$(shasum -a 256 "drizzle/migrations/$TAG.sql" | awk '{print $1}')"
export SISUKAS_TEST_BACKUP_SHA256='<verified SHA-256 of private Test backup>'
export SISUKAS_TEST_MIGRATION_APPROVAL="APPLY_TEST_$TAG"

# WRITES to Supabase Test. The reviewed SQL hash must be independently approved.
npm run db:migrate:test -- "$TAG"
npm run db:verify:test
```

The `shasum` command only computes a digest; **comparing it against the separately reviewed digest is the operator's responsibility**. The backup hash variable records evidence; the wrapper does not itself open or validate that backup. An environment variable token is an additional guard, not a substitute for authorization. The wrapper uses Drizzle's versioned migrator; it refuses to run when the journal has not been adopted or has diverged from the repository. It requires exactly one pending migration per invocation. PostgreSQL DDL may have side effects or non-transactional statements: check migration-specific transaction and rollback behavior *before* approval.

**Postflight:** independently inspect applied hash/timestamp and affected schema objects, review RLS/grants and data invariants, check Test backend `/health`, and manually smoke the affected API/UI. Save the approved commit, SQL hash, backup identifier, operator, execution result, and postflight in a private change record. If connection drops around commit, treat the result as unknown: inspect the journal read-only before any retry.

### Production deployment — deliberately blocked

```bash
npm run db:preflight:prod
npm run db:migrate:prod:dry-run
npm run db:migrate:prod
npm run db:verify:prod
```

**All four commands deliberately refuse.** Production still has its legacy migration journal and is missing the provider-identity index (`0001`) tracked in #218. The historical record must be preserved. A separately reviewed baseline-only adoption plan, #218 execution and postflight, and an operator-approved release process are required before routine Production commands can be enabled. Do **not** copy Test's journal markers or bypass the guard by running Drizzle directly against Production.

Once reconciliation is done, the desired release order is: reviewed local/CI migration → approved Test migration and smoke → Production preflight and backup → separate Production migration approval → schema/data verification → compatible backend promotion. Application deployment workflows must not automatically run DB migrations.

### Common stop conditions

- Unexpected journal hash/timestamp, missing baseline marker, or schema drift.
- `db:generate` edits previously applied SQL or rewrites canonical snapshots.
- Multiple pending migrations with incompatible dependency/rollout ordering.
- Production database URL or unverifiable target identity.
- Backup not verified, missing TLS CA, connection through transaction pooler, or competing DDL.
- An error after a partially applied migration or a dropped connection during a commit.

Do **not** delete or edit journal rows to make the migrator pass. Investigate and use an independently reviewed recovery plan. The historical #197 runbooks remain archived for investigation, not normal operation.

## Current maintenance workflow (November 30, 2026)

**This documentation-suite page is the authoritative runbook.** The short `backend/README.md` and `backend/DATABASE.md` point here, rather than maintaining a second copy.

The recovered history has two immutable migrations: `0000_sisukas_baseline` and `0001_provider_identity`. Future changes are appended to the same Drizzle journal. In `backend/`:

```bash
# After editing src/db/schema.ts
npm run db:generate
npm run db:migrate:local
npm run db:check
npm run db:test:docker

# For policies/grants/triggers not modeled by the schema
npm run db:generate:custom -- <migration_name>
```

The Test migration journal was successfully adopted on November 30, 2026 and independently verified; user-facing application smoke testing also passed. Routine Test migrations now have a manually gated operator procedure: `npm run db:preflight:test`, `npm run db:migrate:test:dry-run`, a separately approved `npm run db:migrate:test -- <tag>`, followed by `npm run db:verify:test` and application-level smoke checks. **The dry run produces only a plan; it does not execute SQL.** Review the full runbook and independently confirm Test identity, TLS, a usable backup, the exact SQL checksum and authorization before any shared-database write.

**Production remains blocked.** Its historical migration journal has not been reconciled and the provider-identity uniqueness migration belongs to #218. `db:migrate:prod` and related commands intentionally refuse; do not bypass the guard with direct Drizzle execution. Never use an application deployment to run pending database migrations automatically.

| Environment | History | Routine migration operation |
| --- | --- | --- |
| Local Compose PostgreSQL 17 | Canonical history | `npm run db:migrate:local` |
| Disposable CI | Canonical history | Isolated integration harness |
| Supabase Test | Canonical markers adopted on 2026-11-30 | Reviewed, manually gated Test command |
| Supabase Production | Legacy journal, canonical baseline pending | **Disabled pending #218 and reconciliation** |

The historical observations below (including references to an absent Test journal) describe **pre-adoption conditions** and must not be treated as current Test status.

## Database boundaries

Sisukas uses PostgreSQL hosted on Supabase for application data. The Express backend uses Drizzle and Better Auth; the Supabase Auth/Data API clients found in the repository are used by the legacy RLS integration harness, not the main backend runtime.

| Boundary | Where | Purpose |
| --- | --- | --- |
| Runtime database | `backend/src/db/schema.ts`, backend database connection | Tables, constraints, and backend persistence |
| Drizzle tooling | `backend/drizzle.config.cjs`, `backend/package.json` | Schema generation, migration, or direct schema push |
| Canonical migration history | `backend/drizzle/migrations/`, including `meta/_journal.json` | Version-controlled SQL, snapshots, and migration metadata (#197) |
| Custom SQL | `backend/drizzle/sql/0001_*.sql` through `0005_*.sql` | RLS enablement, policies/grants, active-plan invariant, standalone Calendar preference migration |
| RLS integration tests | `backend/tests/rls.*.test.ts`, `rls.setup.ts` | Supabase Auth sessions and Data API requests exercising policies |
| Database migration journal | `drizzle.__drizzle_migrations` | Drizzle's database-side record of applied migrations, when present |

`DATABASE_URL` identifies a PostgreSQL connection. `SUPABASE_URL` identifies a Supabase API project. These settings are independent and **can silently refer to different projects**.

## Environment variables

Run backend commands from `sisukas/backend/`. Confirm current names in the backend `.env.example`, `drizzle.config.cjs`, and test setup; do not infer them from another service's configuration.

| Variable | Used by | Notes |
| --- | --- | --- |
| `DATABASE_URL` | Drizzle CLI and PostgreSQL connection tooling | Includes database host, username, and password; do not print it or pass it as a command argument in logs |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Backend DB configuration, where configured | May differ from the URI; check which settings the invoked command actually reads |
| `SUPABASE_URL` | RLS test Supabase clients | Must be the intended **test** project API URL |
| `SUPABASE_PUBLISHABLE_KEY` | RLS test non-administrative client | Match the same test project |
| `SERVICE_ROLE_KEY` | Legacy RLS test administrative client | Privileged legacy key, read by the test setup; planned replacement with a Supabase secret key |
| `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PGSSLMODE` | `psql` and `pg_dump` | PostgreSQL CLI settings; these tools do **not** automatically read `.env` or `DATABASE_URL` |

> [!WARNING]
> `.env` and `.env.test` may be loaded by different processes. `source .env` does **not** necessarily export variables in the shell, and dotenv may retain existing exported values depending on its configuration. In November 2026, obsolete `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, and administrative credentials in `.env.test` caused misleading PostgREST schema-cache failures even while `DATABASE_URL` correctly targeted test. Never assume that a working database connection proves the RLS test clients point to the same project.

### Identify the target

The following read-only command prints the database connection endpoint **without its password**. For a Supabase pooler URI, the username convention `postgres.<project-ref>` gives the project reference. A direct URI or local database may not encode it; check the Supabase **Connect** panel instead.

```bash
cd backend
node <<'NODE'
require('dotenv').config({ quiet: true });
const url = new URL(process.env.DATABASE_URL);
const username = decodeURIComponent(url.username);
console.log({
  host: url.hostname,
  port: url.port || '5432',
  database: url.pathname.slice(1),
  projectRef: username.startsWith('postgres.')
    ? username.slice('postgres.'.length)
    : '(verify in Supabase Connect)',
});
NODE
```

Verify `SUPABASE_URL` separately from the **test** project's dashboard. Compare the project ref of every Supabase test client and the database target before running the test suite. Key values must never be printed. For the application database, the target is often a Supabase pooler (`6543` for transaction pooling); direct or session connections are more appropriate for schema tools, using the connection URI supplied by the dashboard rather than guessing a port.

## PostgreSQL connection

Install a `psql` and `pg_dump` client whose major version is compatible with the server (the November 2026 Supabase servers ran PostgreSQL 17). On macOS, `brew install postgresql@17` provides the corresponding clients; check which binary your shell resolves.

```bash
psql --version
pg_dump --version
```

When `.env` contains `DATABASE_URL`, the following one-off Node wrapper avoids putting the password in process command arguments and keeps `psql` interactive even when JavaScript is supplied through a heredoc:

```bash
cd backend
node <<'NODE'
require('dotenv').config({ quiet: true });
const { spawn } = require('node:child_process');
const fs = require('node:fs');
const uri = new URL(process.env.DATABASE_URL);
const tty = fs.openSync('/dev/tty', 'r');
const child = spawn('psql', ['-X', '-v', 'ON_ERROR_STOP=1'], {
  stdio: [tty, 'inherit', 'inherit'],
  env: {
    ...process.env,
    PGHOST: uri.hostname,
    PGPORT: uri.port || '5432',
    PGDATABASE: uri.pathname.slice(1),
    PGUSER: decodeURIComponent(uri.username),
    PGPASSWORD: decodeURIComponent(uri.password),
    PGSSLMODE: 'require',
  },
});
child.on('error', error => { console.error(error.message); process.exitCode = 1; });
child.on('exit', code => { process.exitCode = code ?? 1; });
NODE
```

In `psql`, inspect the connected role (`current_database()` is usually `postgres` in **both** Supabase projects, so it does not identify the project):

```sql
SELECT current_database(), current_user, current_schema();
```

Use `\q` to exit. The older `psql` 14 client may connect to PostgreSQL 17 but can warn about unsupported features; prefer version 17 for exports.

## Inspect schema and RLS

All queries in this section are read-only. Before migration `0005`, the November 2026 baseline comprised ten application tables (`account`, `course_grades`, `course_snapshots`, `favourites`, `feedback`, `plan_instances`, `plans`, `session`, `user`, `verification`).

### Tables and policies

```sql
SELECT tablename, rowsecurity AS rls_enabled
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;

SELECT tablename, policyname, roles, cmd, qual, with_check
FROM pg_policies
WHERE schemaname = 'public'
ORDER BY tablename, policyname;

SELECT tablename, count(*) AS policy_count
FROM pg_policies
WHERE schemaname = 'public'
GROUP BY tablename ORDER BY tablename;
```

Expected **after the initial test repair, before Calendar migration `0005`**: nine tables with RLS enabled; `course_snapshots` without RLS; 33 policies in total. **After `0005` on Supabase Test**, two Calendar tables add two RLS-enabled tables and eight policies (11 RLS tables, 41 policies in the `public` schema assuming no other changes). Supabase Production received `0005` on 14 November 2026; the prior Calendar-free state is retained here only as the pre-migration baseline. The RLS scripts protect `"user"`, `account`, `session`, `verification`, `favourites`, `feedback`, `plans`, `plan_instances`, and `course_grades`. `verification` has one deny-all policy for `authenticated`; the other eight tables have four CRUD policies each. This matches the reviewed production *policy definitions*; grants require separate inspection.

```sql
SELECT table_name, grantee,
       string_agg(privilege_type, ', ' ORDER BY privilege_type) AS privileges
FROM information_schema.role_table_grants
WHERE table_schema = 'public'
  AND grantee IN ('anon', 'authenticated', 'service_role')
GROUP BY table_name, grantee
ORDER BY table_name, grantee;
```

A table having RLS enabled or a policy existing does not prove the backend query is subject to it. The policies use Supabase `authenticated`/`auth.uid()`; Better Auth does not automatically supply that identity in a direct PostgreSQL connection. Database owners and other privileged roles may bypass RLS. Check the API's ownership checks independently. Assess the Data API's exposed tables and grants separately; `course_snapshots` is currently the exception to the nine-table RLS configuration.

### Active-plan invariant

Two complementary objects protect the active-plan invariant:

- Deferred constraint trigger `plans_exactly_one_active_per_user` calls `enforce_exactly_one_active_plan()` and checks **exactly one** active plan when a user has plans.
- Partial unique index `plans_one_active_per_user` prevents **more than one** active plan per user, including conflicting concurrent writes.

```sql
SELECT tgname, pg_get_triggerdef(oid) AS definition
FROM pg_trigger
WHERE tgrelid = 'public.plans'::regclass AND NOT tgisinternal;

SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public' AND tablename = 'plans'
ORDER BY indexname;

SELECT user_id, count(*) AS active_plans
FROM public.plans
WHERE is_active = true
GROUP BY user_id HAVING count(*) > 1;
```

Both objects were ultimately verified in **test** and **production**. If the index is missing in a future environment, first examine duplicate active plans, pause writes, and apply a reviewed migration; do not recreate it blindly. The repository's `0004_enforce_exactly_one_active_plan.sql` was already reflected in both databases and should not be rerun just to repair migration metadata.

## Compare environments

To compare the public schema without exporting rows, use a PostgreSQL 17 `pg_dump` with `--schema-only --schema=public --no-owner --no-privileges`. Use **separately verified** test and production connections and unique output filenames. Example when `PG*` variables already point to the intended project:

```bash
pg_dump --schema-only --schema=public \
  --no-owner --no-privileges --file=test-schema.sql
# Switch to the separately verified production connection before exporting:
pg_dump --schema-only --schema=public \
  --no-owner --no-privileges --file=production-schema.sql

diff -u test-schema.sql production-schema.sql
```

> [!WARNING]
> `pg_dump` does not read `DATABASE_URL` automatically. Confirm the `PG*` environment for **each** export; don't infer that both files came from distinct databases merely because their names differ. An invalid credential or old output file can produce a misleading comparison. Check the exit status and modification time of both files, and don't compare failed or stale dumps.

The November 2026 corrected dumps differed in the test database's missing RLS configuration (nine table flags and 33 policies) and its initially absent `plans_one_active_per_user` index. The policies were restored by the three tracked SQL scripts and the index was later verified in test. This does **not** demonstrate equivalence of ownership, grants, external schemas, or Supabase-managed objects: the dump options intentionally exclude some of those concerns.

## Migration history

**The supported contributor workflow uses canonical versioned migrations, not schema push.** `npm run db:push` is disabled; `npm run db:migrate` is restricted to deliberately disposable databases. From `backend/`, use `npm run db:generate` to generate SQL from `src/db/schema.ts`, `npm run db:migrate:local` to apply it to the persistent Compose-managed PostgreSQL 17 database, and `npm run db:check` / `npm run db:test:docker` for offline and isolated-database validation. See [Local Development](../running-locally/) and [Environment Variables](../env/).

The local journal is `backend/drizzle/migrations/meta/_journal.json`; the database-side journal is `drizzle.__drizzle_migrations`. The canonical baseline and provider-identity migrations have timestamps `1795000000000` and `1795000001000`, respectively. **Creating a new local database is not the same operation as adopting migration history on existing Supabase projects.** Test/Production adoption remains a separately reviewed administrative procedure.

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_name = '__drizzle_migrations';

-- Run only if the table exists:
SELECT id, hash, created_at,
       to_timestamp(created_at / 1000.0) AS migration_time
FROM drizzle.__drizzle_migrations
ORDER BY created_at, id;
```

### Historical investigation (before #197 recovery)

| Artifact / database | Observation |
| --- | --- |
| Earlier checkout `drizzle/meta/_journal.json` | `0000_daffy_salo` (timestamp `1769645984749`), `0001_illegal_the_fallen` (`1771736529154`) |
| Earlier checkout snapshots | `0000_snapshot.json` has nine application tables; `0001_snapshot.json` adds `course_snapshots` |
| Version-controlled custom SQL | `drizzle/sql/0001_rls_enable.sql` through `0005_calendar_visibility_preferences.sql` |
| Earlier generated historical `.sql` files | Missing from the inspected checkout; local snapshots and journal were also untracked |
| Production journal | One row, with `created_at = 1769645984749`, matching local `0000` |
| Test journal | `__drizzle_migrations` absent at the time of inspection |
| Deployed `course_snapshots` | Present with matching inspected definitions and indexes in both projects, despite missing recorded `0001` |

The table above records **pre-recovery findings**, not the current version-controlled migration layout. The recovered canonical migration chain lives under `backend/drizzle/migrations/`. Those historical findings explain why shared database adoption requires independent state checks.

`created_at` is a migration timestamp; do not interpret it as proof of when a migration was executed. A snapshot isn't executable SQL, and an installed table is not proof that a migration was tracked. **Do not copy journal rows, invent replacement SQL hashes, recreate existing tables, or run historical migrations against either existing project.** Recover the migration sequence and test it on a disposable database before reconciling histories.

Custom SQL currently owns RLS grants/policies (`0001`–`0003`) and the deferred active-plan trigger (`0004`). These were applied independently of a confirmed shared Drizzle migration sequence. Future work should establish one reviewed, version-controlled execution path, including custom SQL, environment checks, and rollback/recovery instructions. See [Drizzle migrations](https://orm.drizzle.team/docs/drizzle-kit-migrate) and [custom migrations](https://orm.drizzle.team/docs/kit-custom-migrations).

### New database changes

For local development, change `backend/src/db/schema.ts`, generate and review canonical migration SQL, then apply it using `npm run db:migrate:local`. Validate with `npm run db:check` (no database) and `npm run db:test:docker` (temporary PostgreSQL 17). The persistent Compose database is intentionally independent of the historical Test and Production states. Never edit migration hashes or manually add journal entries as part of ordinary development.

Until shared database migration histories have been individually reconciled and approved, deploy changes with a separately reviewed environment-specific plan. Confirm the target Supabase project, preserve backups, test on Test before Production, and avoid replaying the baseline against existing tables. The `#197` journal-adoption scripts are **not contributor migration commands**.

## Calendar preference migration (`0005`)

`backend/drizzle/sql/0005_calendar_visibility_preferences.sql` creates `calendar_hidden_groups` and `calendar_occurrence_overrides`, their constraints, grants, and eight RLS policies. `backend/drizzle/sql/verify_0005_calendar_visibility_preferences.sql` provides read-only structural inspection. The migration was applied to **Supabase Test and Production** by 14 November 2026. Production execution completed with `COMMIT`, and read-only verification matched the Test structure. Calendar persistence validation (#192) completed on Supabase Test and staging: all 37 tracked scenarios passed. Production deployment was subsequently reported successful; guest smoke passed 4/4; authenticated Production Calendar smoke remains separately pending. See [Calendar Visibility Testing](../calendar-visibility-testing/) for the reproducible evidence.

The application uses a SHA-256 physical occurrence-key index while retaining and checking the original serialized key. No historical generated Drizzle migration should be replayed to install this standalone SQL. #197 owns migration-history recovery.

For **new or disposable environments only**, after confirming the target and reviewing the SQL, use the following in `psql` from `backend/` **only when the migration has not already been installed**. Do **not** rerun the migration in Test or Production:

```sql
\set ON_ERROR_STOP on
\i drizzle/sql/0005_calendar_visibility_preferences.sql
\i drizzle/sql/verify_0005_calendar_visibility_preferences.sql
```

The migration is not written as a re-runnable `IF NOT EXISTS` script: an already-present table should trigger investigation rather than a second application. The verification script is safe to repeat. Inspect `pg_constraint`, `pg_indexes`, `pg_policies`, and `pg_tables` if the structure differs; do not attempt to repair it by blindly rerunning the migration. Record the project reference, timestamp, SQL checksum, and result in the deployment/issue log.

### Test suites

From `backend/`, Vitest loads `.env.test`. Verify `DATABASE_URL` targets Supabase Test and `CALENDAR_TEST_PROJECT_REF` matches the dashboard. Only the opt-in flags are needed on the command line:

```sh
CALENDAR_DB_TEST=yes npx vitest run tests/integration/calendarPreferences.db.test.ts --no-file-parallelism
CALENDAR_HTTP_TEST=yes npx vitest run tests/integration/calendarPreferences.http.test.ts --no-file-parallelism
```

The database test directly exercises the Drizzle service. The HTTP test creates Better Auth fixtures, starts an in-process Express server, and exercises cookie-based authorization through the Calendar routes. **Both create and remove test records and must never point to production.** See `backend/tests/integration/README.md` in the application repository for preflight and cleanup details.

> [!WARNING]
> Migration `0005` has **already been applied to Production** for v0.9.0. Do **not** rerun it. The incomplete Drizzle journal remains independent of the verified deployed schema; see #197.

### Recorded Production `0005` application (14 November 2026)

- SQL file: `backend/drizzle/sql/0005_calendar_visibility_preferences.sql`.
- SHA-256: `71c874731dd75e9766461ffd105bb81ddd565bfc6c0bf38c0d363f6506aec524`.
- Operator reported a pre-migration backup and verified `plans(id uuid, user_id text)`, `auth.uid()`, SHA-256 support, and absence of both target tables before execution.
- `psql` returned a successful transaction ending in `COMMIT`.
- Read-only verification found **2 tables, 12 columns, 13 constraints, 2 PK indexes, 8 RLS policies, 8 authenticated CRUD grants and no anonymous grants**, with RLS on both preference tables. The existing `plans_exactly_one_active_per_user` trigger remained present.
- Production deployment of v0.9.0 was subsequently reported successful. Guest Playwright smoke: **4/4 passed**. Authenticated Production smoke has not been reported.
- The Production Drizzle journal contained only one earlier row before application; the standalone migration did **not** repair or populate that history. Continue #197 rather than editing the journal manually.

### Production preflight and read-only verification (future migrations)

At the release checkpoint (not during routine development):

1. Confirm that the #192 validation commits are included in the release candidate, review the final frontend/backend commit SHAs, and re-run relevant checks on the release candidate. See [Calendar Visibility Testing](../calendar-visibility-testing/).
2. Verify the intended Production project reference, sanitized connection endpoint, and role **independently** of Test. Back up/export the schema using the read-only [environment comparison procedure](#compare-environments), and confirm `0005` has not already been applied. Review SQL checksum and the existing Drizzle migration-history warning (#197).
3. Review the exact standalone `0005` SQL, grants, constraints, digest-index behavior, and RLS policies. Arrange a maintenance/rollback plan and a coordinated deployment order so production routes cannot query missing tables. Record ownership and release approval before executing any DDL.
4. If approved, apply the **reviewed** standalone SQL using the designated migration procedure and record the project reference, timestamp, checksum, and result. Do not run historical `db:migrate`, `db:push`, or manually edit the Drizzle journal to force synchronization.
5. After migration, run only **read-only** structural checks against Production (using `verify_0005_calendar_visibility_preferences.sql`, `pg_tables`, `pg_policies`, `pg_indexes`, and `pg_constraint`). Compare results with the reviewed Test structure; keep the opt-in database, HTTP, and RLS fixture tests pointed at **Test only**.
6. Coordinate the backend/frontend deployment, then perform a limited authenticated smoke check with an explicitly approved noncritical test plan. This writes preferences, so it is **not** a read-only check; confirm authorization and cleanup before doing it. Create the release tag only after the deployed commit and smoke-check outcome are confirmed.

> [!WARNING]
> A schema verification query does not prove application authorization. Better Auth ownership checks must be verified through Test integration tests before deployment, and mutating test harnesses must never target Production.

## RLS integration tests

The RLS suite is separate from Better Auth runtime tests. It uses Supabase's Data API and Auth, with administrative credentials for setup and cleanup and restricted authenticated clients for assertions. It **mutates** the target Supabase project and must never run against production.

```bash
cd backend
# First verify .env.test points entirely to the intended TEST Supabase project.
npm run test:rls -- --run --no-file-parallelism
```

The current `package.json` script invokes `vitest tests/rls.*.test.ts`. Without `--run` it enters watch mode. Sequential files reduce concurrency but **do not reduce total logins** if `setupRLSTest()` signs in two users before each test.

In November 2026, the test suite contained 7 files and 45 tests. The production project passed 45/45 during an investigation run, but **running these tests on production is not safe operational practice and must not be repeated**. The test project passed 30/45 before HTTP 429 auth rate limiting interrupted later setup calls. The observed project sign-up/sign-in limits were 30 requests/5 minutes (test) and 60 requests/5 minutes (production), per IP. Worker-count changes alone did not solve this. These are historical diagnostic results, not permanent assertions about service configuration.

> [!WARNING]
> The harness was observed to use a legacy administrative `SERVICE_ROLE_KEY`. Replace it with a project secret (`sb_secret_...`) through a separately tested migration before Supabase retires legacy keys. As of Supabase's October 29, 2026 guidance, legacy `anon` and `service_role` keys are planned for deprecation by the end of 2026. Do not expose either key to the browser or Git. See [Supabase API key migration](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys).

### Troubleshooting

| Symptom | Likely cause / next check |
| --- | --- |
| `password authentication failed` | Wrong `DATABASE_URL`, stale shell `PG*` variables, or credentials for a different project; inspect *redacted* host/project ref |
| `psql` opens then immediately exits from `node <<'NODE'` | Heredoc consumed stdin; use the interactive `/dev/tty` wrapper above rather than inheriting Node's EOF |
| `pg_dump` rejects server version | Old client; use PostgreSQL 17 client for PostgreSQL 17 server |
| `pg_dump` outputs appear unexpectedly identical | Ensure each export succeeded and came from the intended project; inspect exit codes, timestamps, and sanitized endpoint |
| `Could not query the database for the schema cache` | In the 2026 incident, stale `SUPABASE_URL` and API keys in `.env.test`; verify those **before** changing PostgREST schema settings |
| `PGRST205` table missing from schema cache | Verify Data API's exposed schema/table and service role grants (separate from RLS policies) |
| HTTP `429 over_request_rate_limit` | Supabase Auth sign-in requests; compare **Authentication → Rate Limits**, reduce repeated sign-ins, and use an isolated test project |
| `teardownRLSTest` receives undefined `context` | Setup failed first; teardown must guard incomplete initialization and safely clean up partially created users |
| Tests pass against one Supabase project only | Check URLs, project refs, rate limits, key provenance, and whether `.env.test` overrides or inherits shell environment |
| RLS enabled but backend reads unrestricted rows | Inspect DB role and authorization: direct Better Auth/Drizzle queries do not automatically use `auth.uid()`; privileged roles can bypass RLS |
| `db:migrate` encounters existing objects or missing migration files | Stop: migration metadata is incomplete. Do not bypass errors with journal edits or `db:push` on shared projects |

## Related documentation

- [Environment Variables](../env/) — Backend and test-only secrets.
- [Local Development](../running-locally/) — Start the services.
- [Row-Level Security](../../securities/row-level-security-testing/) — Security model and test design.
- [Route Protection](../../securities/route-protection/) — Better Auth authorization boundaries.
- [Calendar Schema](../../architecture/calendar-visibility-schema/) — Implemented backend preference tables, deployed to Supabase Test and Production for v0.9.0.
- [Calendar Preference API](../calendar-preference-api/) — Endpoint contract and integration-test workflow.
