---
weight: 7
title: "Developer Guide"
description: "Practical instructions for building, testing, running, and maintaining Sisukas."
---

> [!NOTE]
> The Developer Guide answers **what to do in the repository and how to do it**. Commands, environment requirements, API usage, maintenance, and failure recovery belong here. Architectural reasoning and stable data contracts live in [Architecture](../architecture/), not in duplicate explanations on these pages.

## Get started

- [Local Development](./running-locally/) — Start the services, configure local HTTPS, and troubleshoot startup.
- [Environment Variables](./env/) — Configure each service safely.
- [Makefile Reference](./makefile/) — Understand setup and maintenance targets.
- [Frontend UI Conventions](./frontend-ui-conventions/) — Shared styling tokens, responsive rules, accessibility, and intentional exceptions.
- [State Conventions](./stores/) — Prescriptive Svelte store patterns for contributors.

## Database and data maintenance

- [Database Migrations](./database-migrations/) — Add tables or custom SQL, generate reviewed migrations, apply locally, and follow Test release gates.
- [Database Operations](./database-operations/) — Inspect, compare, and troubleshoot PostgreSQL environments, RLS, and migration history.
- [Data Pipeline](./data-pipeline/) — Run, validate, reconcile, and publish course datasets.
- [Curriculum Metadata](./curriculum-metadata/) — Maintain curated curriculum source files and validation.
- [Historical Records](./historical/) — Collect and maintain historical datasets.
- [Transcript Import](./transcript-import/) — Operate and verify the import workflow.

## Service reference

- [SISU Wrapper API](./api/) — Wrapper endpoints and Python library usage.
- [Calendar Preference API](./calendar-preference-api/) — Authenticated Calendar visibility persistence endpoints and integration tests.
- [Calendar Visibility Testing](./calendar-visibility-testing/) — Frontend/backend regression commands, browser acceptance checks, and #192 coverage boundary.
- [Authentication Testing](./authentication-testing/) — Local and controlled authentication test procedures.

## Release and deployment

- [Release Procedure](./release-procedure/) — Prepare a release candidate, coordinate database rollout, deploy, verify, and tag.

## Read the design

- [Authentication Architecture](../architecture/authentication/) and [Authentication Data Model](../architecture/authentication-data-model/) — Identity and session boundaries.
- [Course Data](../architecture/course-data/) — Data ownership and canonical/runtime boundaries.
- [Teaching Events](../architecture/teaching-events/) — Event identity and location contracts.
- [Study-group Loading](../architecture/study-group-loading/) — In-memory retrieval architecture.
- [Calendar Visibility](../architecture/calendar-visibility-preferences/) and [Calendar Schema](../architecture/calendar-visibility-schema/) — Calendar visibility contract and implemented backend schema (Test and Production since v0.9.0).

For component orientation use [System Overview](../system-overview/); for unfinished features use [Under Development](../under-dev/).
