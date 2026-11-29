# Contributing

SourceLens is a human-review aid. Changes should keep evidence inspectable and avoid presenting similarity as proof or probability.

## Before opening a pull request

1. Create a focused branch from `main` and keep unrelated changes out of it.
2. Install development dependencies with `python -m pip install -e ".[dev]"` (add `[storage]` when changing PostgreSQL integration).
3. Run the checks relevant to the change: `ruff check .` and `pytest`. For evaluation changes, also run `python scripts/evaluate.py dataset_new.csv`.
4. Describe the user-visible behavior, limitations, and any migration or configuration impact in the pull request.

## Design expectations

- Preserve source and candidate offsets when changing normalization, chunking, or evidence matching.
- Keep workspace IDs in every persisted repository operation and preserve the database row-level security boundary.
- Do not log document text, API keys, or uploaded file bytes.
- Keep evaluation splits grouped by normalized source hash to prevent leakage.
- Explain metric definitions and dataset limitations; the bundled synthetic dataset is a smoke benchmark, not production evidence.
- Add or update user-facing documentation when an endpoint, setting, workflow, or limitation changes.

## Pull request checklist

- [ ] The change has one clear purpose.
- [ ] Relevant checks pass, or the PR explains why they could not run.
- [ ] API or persisted-data changes are documented.
- [ ] No secrets, private documents, or generated local artifacts are included.
- [ ] Claims about model quality match the available evaluation evidence.
