# Repository Guidelines

## Project Structure & Module Organization
- Keep backend code in `app/`: `main.py` boots FastAPI; `api/` holds routers (tasks, tags, health); `models/` and `schemas/` define SQLAlchemy models and Pydantic payloads; `services/` concentrates business logic and DB sessions.
- Database migrations live in `alembic/` (versioned scripts plus `env.py`).
- Tests go in `tests/` with `unit/` for pure logic and `integration/` for DB/API flows. Seed data and fixtures stay in `tests/fixtures/`.
- Container and deployment assets (Compose, Dockerfiles, Render/Railway manifests) stay in `docker/` or `deploy/`. Documentation drafts land in `docs/`.

## Build, Test, and Development Commands
```bash
python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
uvicorn app.main:app --reload           # run API locally
pytest                                   # run tests
alembic upgrade head                     # apply migrations
alembic revision --autogenerate -m "..." # create migration
docker compose up --build                # containerized dev stack
```

## Coding Style & Naming Conventions
- Python 3.11+, 4-space indent, type hints required on public functions. Use docstrings only when behavior is non-obvious.
- Prefer RESTful path patterns (`/tasks`, `/tags`, `/tasks/{id}/tags`). Use snake_case for modules/functions, PascalCase for Pydantic models and SQLAlchemy models, UPPER_SNAKE_CASE for env keys.
- Format with `black` (line length 88) and import-order with `isort`; lint with `ruff` before opening a PR. Keep responses and error payloads consistent (`detail` field, validation errors via Pydantic).

## Testing Guidelines
- Use `pytest` with `test_*.py` naming. Mirror app modules (e.g., `tests/api/test_tasks.py`).
- Favor fast unit tests; mark DB/API tests with `@pytest.mark.integration`. Target meaningful coverage of task/tag CRUD and tag assignment flows; add regression tests for bug fixes.
- Run `pytest` (or `pytest -m "not integration"` for quick checks) before pushing; ensure migrations apply cleanly against a fresh Postgres instance.

## Commit & Pull Request Guidelines
- Write concise, imperative commit subjects (e.g., `Add tasks router`, `Fix tag assignment validation`). Avoid long descriptions unless needed.
- PRs should include: summary of changes, linked issue, any API contract updates, and `pytest`/`alembic upgrade head` results. Add screenshots of docs or API responses when UI or contract changes.
- Keep branches focused; prefer small, reviewable diffs. Update documentation when routes, schemas, or env vars change.

## Security & Configuration Tips
- Store secrets in `.env`/`.env.local` (never commit them); reference via Pydantic settings or environment lookups.
- Use least-privilege DB roles for local and deployment configs. Rotate keys if committed accidentally and document remediation steps in the PR.
