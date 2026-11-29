# Breachpoint

A self-hosted, Jeopardy-style **team CTF (Capture The Flag) platform**. Teams of up to 4 players solve challenges, submit flags and compete for points. Built for events of about 25 teams (100 players), with design headroom up to 50 teams (200 players).

CTFd was used as a feature reference. No CTFd code is included.

## Status

| Phase | Scope | State |
|---|---|---|
| 1 | Foundation: Docker Compose, Caddy, Postgres, Redis, health check | Done |
| 2 | Auth, roles, sessions, CSRF, rate limiting | Done |
| 2.5 | Event lifecycle (upcoming, live, paused, ended) and audit log | Done |
| 3 | Teams: create, join, roster limits and locking | Done |
| Admin | Event control page (`/admin/event`) | Done |
| 4a | Challenges, categories, flags, tags, visibility, prerequisites | Done |
| 4b | Hints, secure file downloads, scoring design, challenge health check | Done |
| 5 | Flag submission, live scoring, first blood, awards | Backend done, frontend in progress |
| 6 | Public scoreboard and realtime updates | Planned |
| 7 | Admin panel: users, teams, export and import, audit viewer | Planned |
| 8 | Announcements and custom pages | Planned |
| 9 | Per-team challenge instances (optional) | Planned |
| 10 | Security hardening and anti-cheat | Planned |
| 11 | Load tests and end-to-end tests | Planned |
| 12 | Production deployment, backups, runbook | Planned |

Detailed progress is in [`docs/PROGRESS.md`](docs/PROGRESS.md). Scoring rules are in [`docs/SCORING.md`](docs/SCORING.md).

## Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI, SQLAlchemy 2 (async), Alembic, PostgreSQL 16, Redis 7 |
| Frontend | React 18, Vite, TypeScript, Tailwind CSS, TanStack Query |
| Infra | Docker Compose, Caddy reverse proxy |
| Tests | pytest (real Postgres and Redis), Vitest, MSW, ESLint, Ruff |
| CI | GitHub Actions |

## Features

**Accounts and security**
- Registration, login, logout, password change, admin-issued password reset
- Server-side sessions in Redis with HTTP-only cookies and CSRF protection
- Rate limiting on login, registration, team joins and flag submissions (the client IP is taken from Caddy only)
- Roles: `player` and `admin`

**Event control**
- Four lifecycle states (upcoming, live, paused, ended) with a countdown banner that uses server time
- Admin page to start, pause, resume, end, reset and schedule the event
- Audit log for admin actions

**Teams**
- Up to 4 members per team, join secret, captain tools, public team list
- Rosters lock when the event goes live (admins can still replace members)
- Race-safe capacity using row locks and an advisory lock, covered by concurrency tests

**Challenges**
- Categories, tags, Markdown descriptions, connection info, prerequisites and visibility (draft, visible, hidden)
- Static and regex flags (length-limited, unsafe patterns rejected, matched with a timeout)
- Hints with point costs, unlocked once per team
- File attachments with authenticated downloads
- Admin health check for challenges (missing flags, missing files, bad scoring settings)
- Hidden and locked challenges return 404, and flags are never returned by any API

**Scoring and submissions**
- Flag submission with attempt limits, rate limits and constant-time comparison
- Static and dynamic scoring (linear or logarithmic decay), first-blood marking
- Hint costs and admin awards; the score is always computed from solves, hints and awards, never stored as a total
- Append-only score event log
- Submitted values are never echoed or logged

## Quick start

Requirements: Docker Desktop (or Docker Engine with Compose v2) and Git.

```bash
# 1. Configure
cp .env.example .env
# Edit .env: set SECRET_KEY and the database password to your own values.

# 2. Build and start
docker compose up --build -d

# 3. Create the database tables
docker compose exec backend alembic upgrade head

# 4. Create the first admin account
docker compose exec backend python -m app.cli create-admin

# 5. Open the site
#    http://localhost:8080
```

Caddy listens on port **8080** (HTTP) and **8443** (HTTPS) on your machine. Postgres and Redis are not exposed to the host.

| URL | Purpose |
|---|---|
| `http://localhost:8080` | Frontend |
| `http://localhost:8080/api/v1/health` | Backend, database and Redis status |
| `http://localhost:8080/api/v1/event/status` | Public event state and server time |
| `http://localhost:8080/admin/event` | Event controls (admin only) |
| `http://localhost:8080/admin/challenges` | Challenge management (admin only) |
| `http://localhost:8080/challenges` | Challenge board (players on a team) |

After pulling new code, rebuild and migrate:

```bash
docker compose up --build -d
docker compose exec backend alembic upgrade head
```

## Admin guide

1. Create an admin with `create-admin` (above) and sign in on the normal login page.
2. Open `/admin/categories` and create categories.
3. Open `/admin/challenges`, create challenges, add flags, hints and files. Keep a challenge on **Draft** until its flag is added.
4. Open `/admin/event` and press **Start now** (this locks all team rosters).
5. After **Resume**, the scheduled end time is not enforced, so press **End** manually.
6. **Reset to upcoming** puts the event back before the start without deleting any data.

## Event lifecycle

| State | Teams | Challenges, hints, submissions |
|---|---|---|
| Upcoming | Create, join, leave allowed | Closed to players |
| Live | Rosters locked (admins can still replace members) | Open |
| Paused | Locked | Submissions blocked, reading allowed |
| Ended | Locked | Closed |

All code reads the state through the lifecycle service and its capabilities, never by comparing dates directly.

## Running tests

Backend tests run against real, throwaway Postgres and Redis containers (never SQLite):

```bash
docker compose --profile test up -d postgres-test redis-test
docker compose --profile test build backend-test
docker compose --profile test run --rm backend-test alembic upgrade head
docker compose --profile test run --rm backend-test
docker compose --profile test rm -sf postgres-test redis-test
```

Rebuild `backend-test` after every code change. If the test count did not go up after you added tests, the image is stale.

Frontend:

```bash
cd frontend
npm ci
npm run lint
npm run type-check
npm test
npm run build
```

Backend lint:

```bash
cd backend
ruff check app tests
```

## Project structure

```
.
├── AGENTS.md            Rules and roadmap for AI coding agents
├── Caddyfile            Reverse proxy (passes the real client IP)
├── docker-compose.yml
├── .env.example         Every setting, with placeholders only
├── backend/
│   ├── app/
│   │   ├── api/         FastAPI routers (v1)
│   │   ├── core/        Config, database, security, client IP
│   │   ├── models/      SQLAlchemy models
│   │   ├── schemas/     Pydantic schemas
│   │   └── services/    Business logic (lifecycle, teams, challenges, scoring)
│   ├── alembic/         Database migrations
│   └── tests/
├── frontend/
│   └── src/             pages, components, api, hooks, styles
├── docs/
│   ├── PROGRESS.md      What is done and what is next
│   ├── DESIGN.md        Design tokens and UI rules
│   └── SCORING.md       Scoring formulas and rules
└── scripts/             Developer helpers
```

## Security notes

- Passwords are hashed with Argon2. Hashes, tokens and flags are never logged or returned.
- Sessions live in Redis and are revoked on password change and on ban.
- State-changing requests require a CSRF token.
- The client IP header is trusted only from the Caddy proxy network.
- Hidden, draft and locked challenges return 404 to players.
- Flag responses only say correct or incorrect. Submitted values are never echoed.
- Team join secrets are hashed, shown once, and rate limited.
- Never commit `.env`. Only `.env.example` belongs in the repository.

## Troubleshooting

| Problem | Fix |
|---|---|
| Site shows old pages after a change | `docker compose up --build -d`, then hard-refresh (Ctrl+Shift+R) |
| `/admin/event` shows 403 or redirects | You are signed in as a player; sign in with an admin account |
| Backend tests cannot connect | Start the test containers first (see Running tests) |
| Test count did not increase | Rebuild the image: `docker compose --profile test build backend-test` |
| A command opens a `:` prompt in Git | Press `q`, or use `git --no-pager <command>` |
| Port already in use | Change the Caddy port mapping in `docker-compose.yml` |
| Database is empty after an update | Run `docker compose exec backend alembic upgrade head` |

Do not run `docker compose down -v` unless you want to delete the database.

## Development notes

- Work one phase at a time and commit after each phase. Finished phases are tagged `phase-N-done`.
- Admin emergency tools run through the CLI: `docker compose exec backend python -m app.cli --help`.

## Contributing with AI agents

Agents should read [`AGENTS.md`](AGENTS.md) first. It defines the rules, the folder layout and the phase roadmap. Keep `docs/PROGRESS.md` and the status table above updated at the end of every phase.

## License

Not chosen yet. Add a `LICENSE` file before publishing the repository.