# Troubleshooting

## `/v1/analyze` returns 422

Both `source` and `candidate` are required strings of 10–100,000 characters after trimming. The request rejects unknown fields. Send a JSON body with the correct content type.

## Workspace endpoints return 503

The production workflow is not configured when `DATABASE_URL` is absent or database/key configuration cannot be initialized. Confirm that PostgreSQL is reachable and that the required environment variables are present in the API process.

## Workspace endpoints return 401 or 403

Send the `X-API-Key` header. A missing or invalid key returns `401`; a valid key for another workspace returns `403`. Confirm the configured key-to-workspace mapping and use the workspace UUID assigned to that key.

## Upload is rejected

Only TXT, PDF, and DOCX are accepted. The upload limit is 10 MiB and extracted text must not exceed 500,000 characters. PDFs must contain extractable text; scanned image-only PDFs are not OCR-processed. A file's extension must match its file signature.

## Compose API does not start

Check `docker compose ps` and `docker compose logs database migrate api`. The API waits for the database health check and a successful migration job. PostgreSQL is exposed on host port 5433; the API is on port 8000.

## Corpus search has no results after restart

`/v1/corpus/index` builds an in-memory demonstration index. It is not the persistent workspace ingestion API. Re-index the documents after restarting, or use the PostgreSQL-backed workflow.

For deployment configuration, see [LOCAL_DEVELOPMENT.md](LOCAL_DEVELOPMENT.md), [STORAGE.md](STORAGE.md), and [PRODUCTION_WORKFLOW.md](PRODUCTION_WORKFLOW.md).
