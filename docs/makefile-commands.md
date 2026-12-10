# Makefile Command Reference

> Full command inventory for the Auto-Bidder project.  
> Only the most common commands are in the `Makefile` itself — everything below documents both the core and the full set.

---

## Quick Start

```bash
make infra-up          # Start PostgreSQL + ChromaDB
make install           # Install all dependencies
make dev               # Run both servers (backend :5555 + frontend :5556)
make help              # Show available commands
```

---

## Infrastructure (Docker)

| Command | Description | Notes |
|---------|-------------|-------|
| `make infra-up` | Start PostgreSQL + ChromaDB containers | Detached mode (`-d`) |
| `make infra-down` | Stop all Docker containers | |

---

## Backend

### Development Server

| Command | Description | Notes |
|---------|-------------|-------|
| `make backend-dev` | Start backend with hot-reload (port **5555**) | Uses `$(VENV)/bin/uvicorn` |
### Testing

| Command | Description | Notes |
|---------|-------------|-------|
| `make backend-test` | Run **all** backend tests | Uses `backend/venv/bin/pytest` |

### Code Quality

| Command | Description | Notes |
|---------|-------------|-------|
| `make backend-lint` | Lint with ruff | Checks all `.py` files |
| `make backend-format` | Format with black | Modifies files in-place |
| `make backend-typecheck` | Type-check with mypy | Scans `app/` |

### Database Migrations

| Command | Description | Notes |
|---------|-------------|-------|
| `make backend-migrate` | Apply pending DB migrations | Runs `scripts/run_migrations.py` |

### Utilities

| Command | Description | Notes |
|---------|-------------|-------|
| `make backend-venv` | Create Python virtual environment | At `backend/venv/`; uses `uv venv` when available, else `python3 -m venv` |

---

## Frontend

| Command | Description | Notes |
|---------|-------------|-------|
| `make frontend-dev` | Start dev server (port **5556**) | |
| `make frontend-lint` | ESLint check | |
| `make frontend-typecheck` | TypeScript type checking | |

---

## Combined (All-at-once)

| Command | Description | Notes |
|---------|-------------|-------|
| `make install` | Create `backend/venv/`, install backend requirements, then install frontend packages | Uses `uv pip --python backend/venv/bin/python` when `uv` is available, else the venv's `pip` |
| `make dev` | Start **both** dev servers concurrently | Backend :5555 + Frontend :5556 |
| `make lint` | Lint both projects | |
| `make format` | Format backend code | |
| `make typecheck` | Type-check both projects | |
| `make test` | Run backend tests | |
| `make clean` | Clean artifacts from both projects | |

---

## Database

| Command | Description | Notes |
|---------|-------------|-------|
| `make db-migrate` | Apply migrations | Alias for `backend-migrate` |
| `make db-psql` | Open `psql` shell in running container | Connects to `auto_bidder_dev` |

---

## Health / API

| Command | Description | Notes |
|---------|-------------|-------|
| `make health` | Check backend health endpoint | `GET /health` |

---

## Help

| Command | Description | Notes |
|---------|-------------|-------|
| `make help` | List all available commands | Parses `##` comments in Makefile |

---

## Quick Reference (most-used)

```bash
# First time
make infra-up && make install

# Daily development
make dev                 # Both servers
make backend-test        # Run tests
make lint                # Quick lint

# Database
make db-psql             # Inspect data
make db-migrate          # Apply migrations

# Health
make health              # Is the backend up?
```

---

## Tips

- **Port conflicts?** Backend = `5555`, Frontend = `5556`. Both are uncommon ports to avoid collisions.
- **`make help`** greps the Makefile for `##` comments. If you add a new target, add a `## Description` to get auto-documented.
- **Combined commands** (`make dev`, `make lint`, etc.) run sub-targets — check they're available before running the combined version.
