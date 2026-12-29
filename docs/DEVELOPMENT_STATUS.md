# Development status and acceptance checklist

Last verified: 2026-12-29 on macOS with Docker 29 (OrbStack). Rows not listed under "Container stack" that name
`promtool`, `amtool`, `loki`, `promtail`, gitleaks or mmdc were last run on 2026-11-08.
Legend: **PASS** executed with evidence - **NOT EXECUTED** written, not run here - **BLOCKED** cannot run here.

## Executed results

| Check | Command | Result |
| --- | --- | --- |
| Backend tests, SQLite | `pytest tests` | 339 passed, 2 skipped (PostgreSQL-only integration tests) |
| Backend tests, PostgreSQL 16 | `IGUARD_TEST_DATABASE_URL=... pytest tests` | 341 passed (includes 2 concurrency/unique-index tests) |
| Backend coverage (SQLite run) | `pytest --cov=app` | 91% line coverage |
| Backend lint / types | `ruff check .`, `ruff format --check .`, `mypy app` | clean; mypy: 78 source files, no issues |
| Migrations | `alembic upgrade head`, `downgrade`, `alembic check` | up/down OK on SQLite; up/down/check OK on PostgreSQL |
| Frontend unit/UI | `npm test` (Vitest + RTL) | 42 passed |
| Frontend lint / types / build | `npm run lint`, `tsc --noEmit`, `npm run build` | clean; build succeeds |
| End-to-end | Playwright (Chromium) against a real backend (SQLite) + built frontend | 8 passed: login/redirect/bad credentials, every page loads, session survives reload, create server + service via forms, run a check, incident lifecycle from an Alertmanager webhook payload, validation, sign out |
| Prometheus config + rules | `promtool check config/rules` (v3.5.0) | valid; 8 alert rules, 7 recording rules |
| Alertmanager config | `amtool check-config` (v0.28.1, token rendered) | valid |
| Loki / Promtail / Blackbox | `loki -verify-config` (3.5.1), `promtail -check-syntax`, `blackbox_exporter --config.check` | valid |
| Grafana dashboards | JSON parse of all 7 | parse OK (not loaded into Grafana) |
| Compose files | `docker compose config` (dev, prod overlay; missing secrets rejected) | valid |
| Operations scripts | `bash -n`; `install.sh` run in a temp copy | syntax OK; generates mode-600 `.env` with random secrets; refuses to overwrite |
| Secret scan | gitleaks 8.28.0 on the working tree | no leaks |
| Python dependency audit | `pip-audit --strict` | no known vulnerabilities |
| Node dependency audit | `npm audit --audit-level=high` | 0 vulnerabilities |
| Sample payloads | validated against the real schemas | service samples valid; webhook sample matches handler |

Defects found by this verification and fixed: lost updates on `incident.occurrences` under concurrent
workers (found by the PostgreSQL test); a Logs-page query-key bug causing an endless refetch loop; an
Incidents page default sort the API rejects; wrong audit-outcome and notification-event values in two UI
selects; a fixed test secret flagged by the secret scanner.

## Container stack (2026-12-29)

| Check | Result |
| --- | --- |
| `docker compose build` / `up -d` / `scripts/health-check.sh` | all images build, all containers running |
| Playwright against the stack (`:8080`) | 8 passed |
| Prometheus targets | all up |
| Logs in Loki through Promtail | present for the stack's services |
| Recovery agent | real restart of `authentication-service` through the restart-only proxy, plus the allowlisted script |
| `scripts/backup.sh`, `scripts/restore.sh` | succeeded |
| Trivy, HIGH/CRITICAL with a fix, backend and frontend images | 0 |

## Acceptance checklist

| # | Requirement | Status | Evidence / note |
| --- | --- | --- | --- |
| 1 | Backend API (`/api/v1`), JWT/refresh/CSRF, RBAC | PASS | API + RBAC matrix tests, E2E |
| 2 | PostgreSQL + Alembic migrations | PASS | full suite on PG 16, `alembic check` |
| 3 | Incident engine (dedup, flapping, correlation, escalation) | PASS | unit tests + PG concurrency tests |
| 4 | Detector; missing data never opens/clears incidents | PASS | detector tests |
| 5 | Recovery engine safety rules | PASS | recovery tests (dry run, cooldown, breaker, idempotency, sensitive, policy rejection) |
| 6 | Recovery agent (signed, allowlisted) | PASS | module tests + a real container restart |
| 7 | Telegram notifications (optional) | PASS (mocked) | outbox/retry tests with a mocked Telegram API; no real Telegram call was made |
| 8 | Frontend: 18 pages | PASS | build, Vitest, E2E visiting every page |
| 9 | Prometheus/Alertmanager/Loki/Promtail/Blackbox configs | PASS | official validators + running stack |
| 10 | 7 Grafana dashboards | PASS (provisioned) | loaded in Grafana, queries run against live data; panels not reviewed visually |
| 11 | Docker images build | PASS | built locally; CI job `docker` builds them too |
| 12 | Full stack via `docker compose up` | PASS | see "Container stack" |
| 13 | Playwright E2E | PASS | 8/8, against the container stack |
| 14 | CI workflows (lint, mypy, tests, build, docker, vuln, secret, license) | PARTIAL | on GitHub the `docker`, `dependency-audit` and `image-scan` jobs failed; causes fixed and checked locally, awaiting a new run |
| 15 | License check | PASS | passes on GitHub |
| 16 | Docs (README, 14 docs, community files, diagrams) | PASS | Mermaid diagrams validated with mmdc |
| 17 | Screenshots | NOT PRODUCED | none captured; placeholder instructions only, nothing fabricated |
| 18 | Security: no committed secrets, no hardcoded credentials | PASS | gitleaks clean; secrets generated by `install.sh`; demo passwords random |

## Known gaps and risks

- The stack was run on macOS/OrbStack only, not yet on a native Linux host. On OrbStack the root-disk panels stay empty,
  because the VM has no regular `/` filesystem.
- Frontend coverage was not measured. Integration tests for Prometheus/Loki use mocked HTTP transports, not real servers.
- The frontend pins zod 4 with `@hookform/resolvers` 5 and vitest 4; `.npmrc` sets `legacy-peer-deps` because npm's
  resolver fails on the vitest 4 peer graph in this environment.
- Playwright was run with a pre-installed Chromium via `E2E_CHROMIUM_PATH`; CI installs its own.

## Exact next steps

1. Push and confirm the CI and Security workflows pass on GitHub.
2. Run the stack on a native Linux host.
3. Capture screenshots into `docs/screenshots/`.
