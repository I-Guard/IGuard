# Changelog

Format based on Keep a Changelog; versions follow SemVer.

## [Unreleased]

### Fixed
- Frontend image did not build: `.npmrc` was missing from the `npm ci` layer.
- Prometheus crash-looped on an invalid `--web.enable-lifecycle=false` flag.
- Promtail shipped no container logs: its Docker proxy denied the network listing discovery needs.
- Container metrics were empty on Docker 29 (containerd image store): cAdvisor updated, socket path configurable
  through `CONTAINERD_SOCKET`.
- `scripts/install.sh` and `scripts/validate-config.sh` now work on macOS (BSD `sed`/`stat`).
- Security workflow: `pip-audit --strict` failed on the unpublished project itself; the pinned Trivy action no
  longer existed (now pinned by commit).

### Security
- Updated vite, react-router-dom (v7), jsdom, typescript-eslint and transitive packages: `npm audit` reports 0.
- Frontend image moved to `nginx:1.30-alpine-slim` (still running as uid 101).

## [1.0.0] - 2026-11-08

Initial release (first public version of the repository; no earlier releases exist).

### Added
- FastAPI backend (`/api/v1`): auth (Argon2id, JWT + rotating refresh tokens, CSRF), RBAC, servers, services,
  incidents, recovery, logs, alerts, reports, audit logs, users, settings.
- Incident engine (fingerprint dedup, flapping, correlation, escalation) and detector.
- Allowlisted recovery engine with dry run, cooldowns, circuit breaker, idempotency; signed recovery agent.
- Telegram notifications through a transactional outbox.
- React dashboard with 18 pages.
- Docker Compose stack: Prometheus, Alertmanager, Loki, Promtail, Grafana (7 dashboards), exporters, Nginx.
- Operations scripts, CI workflows, documentation.
