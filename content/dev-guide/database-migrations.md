---
weight: 6
title: "Database Migrations"
description: "Create and apply version-controlled Drizzle migrations, locally and through controlled Test and Production release gates."
---

> [!IMPORTANT]
> Start with [Local Development](../running-locally/) to configure local PostgreSQL. This guide is the maintained migration procedure, not a recovery-history tutorial. Production migration commands are still blocked until the separate #197/#218 reconciliation.

## Migration lifecycle

This page is the **single maintained contributor and operator migration guide**. The backend README contains only a quickstart and links; historical recovery details remain in their original records.

> Current scope (2026-11-30): Test adopted the immutable `0000`/`0001` history and passed application smoke checks; Production still has a historical journal and **is not authorized for routine migration execution**. This document replaces historical #197 recovery steps for day-to-day changes. A Test-only operator command is provided; Production commands intentionally refuse.

### Roles and source of truth

- `src/db/schema.ts`: Drizzle-managed tables/columns/indexes.
- `drizzle/migrations/*.sql`, `meta/_journal.json`, snapshots: **one ordered history**. Never rewrite a migration already applied to Test or Production.
- `drizzle/migrations/baseline-manifest.json`: pins only the first two recovered migrations forever; later migrations are append-only and do **not** belong in this immutable manifest.
- `drizzle/sql/`: historical standalone scripts; do not extend or rerun them as a parallel new-migration history.
- `scripts/db/`: maintained local/Test migration guards and operator commands.
- `tests/migration_recovery/`: offline regression tests and disposable Docker integration runners.
- `scripts/migration_recovery/`: one-time recovery procedures and SQL fixtures, not routine deployment.

### Example 1: Add a table

**Which file do I edit?** Add a Drizzle table declaration to
`backend/src/db/schema.ts`, following the existing `pgTable` definitions.
Do not hand-create the corresponding SQL file. Running `npm run db:generate`
creates the next `backend/drizzle/migrations/000N_*.sql` and updates
`backend/drizzle/migrations/meta/`.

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

**Which file do I edit?** Generate a custom migration with the command below,
then edit the newly created `backend/drizzle/migrations/000N_*.sql`.
The SQL joins the same Drizzle journal as schema-generated migrations.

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


## Related guides

- [Local Development](../running-locally/) — initial service setup and local PostgreSQL.
- [Database Operations](../database-operations/) — inspections, historical migration state, RLS tests and troubleshooting.
- [Row-Level Security](../../securities/row-level-security-testing/) — authorization testing.
