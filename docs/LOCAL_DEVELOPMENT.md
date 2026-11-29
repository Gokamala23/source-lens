# Local development

## Python environment

Use Python 3.11 or newer and install the editable package with development tools:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -e ".[dev]"
uvicorn plagiarism_detection.api:app --reload
```

The web interface is served at `http://127.0.0.1:8000`; interactive API docs are at `/docs`. The ordinary pairwise endpoint works without PostgreSQL.

## PostgreSQL workflow

The authenticated ingestion workflow requires PostgreSQL with pgvector and API key configuration. Copy `.env.example` into a local environment file if your shell tooling loads one, then start the compose stack:

```bash
docker compose up --build
```

Compose binds the API to `127.0.0.1:8000` and PostgreSQL to `127.0.0.1:5433`. The migration service waits for the database health check; the API waits for migrations to finish. The example password and API key are for local development only.

To stop the stack, run `docker compose down`. To also discard its local database volume, run `docker compose down --volumes`; that permanently removes the local database contents.

## Useful commands

```bash
sourcelens source.txt candidate.txt
ruff check .
pytest
python scripts/evaluate.py dataset_new.csv
```

`sourcelens --help` lists CLI options. See [STORAGE.md](STORAGE.md) for migrations and [PRODUCTION_WORKFLOW.md](PRODUCTION_WORKFLOW.md) for endpoint behavior.
