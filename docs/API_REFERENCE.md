# HTTP API reference

Start the development server with `uvicorn plagiarism_detection.api:app --reload`. Open `/docs` for the generated OpenAPI interface. JSON validation failures use FastAPI's standard `422` response.

## Health

`GET /health` returns the service status and package version. `GET /` serves the review interface.

## Pairwise analysis

`POST /v1/analyze` accepts `source` and `candidate` strings. Each must contain 10–100,000 characters after whitespace trimming; extra fields are rejected.

```json
{"source":"Known source passage with enough text.","candidate":"Candidate passage with enough text."}
```

The response contains a bounded `similarity_score`, a `verdict`, component scores, candidate coverage, evidence passages with half-open character offsets, and a versioned `method`. A score is a review signal, never a probability or misconduct finding.

## In-memory corpus retrieval

- `POST /v1/corpus/index` replaces the in-memory index with the submitted documents. It accepts 1–1,000 documents, each with a non-empty `document_id` and 10–500,000 characters of text. Optional chunk settings are `max_tokens` (8–1,000, default 120) and `overlap_tokens` (0–500, default 24).
- `POST /v1/corpus/search` accepts a query (3–100,000 characters), `top_k` (1–100, default 10), and `candidate_k` (1–500, default 50). Results include passage text, source offsets, score, and retrieval ranks.

This demonstration index is process-local and is lost when the process restarts. Use the authenticated workflow API for persisted workspace ingestion.

## Workspace workflow

These endpoints require `X-API-Key` and a configured PostgreSQL database. The key must be bound to the requested workspace UUID.

- `POST /v1/workspaces/{workspace_id}/documents` uploads a TXT, PDF, or DOCX file and returns `202` with a job identifier. Upload size is limited to 10 MiB; extracted text is limited to 500,000 characters.
- `GET /v1/workspaces/{workspace_id}/jobs/{job_id}` returns the job's safe status fields.
- `POST /v1/workspaces/{workspace_id}/feedback` stores one of `accepted_match`, `dismissed`, `properly_cited`, or `common_phrase`, with optional note up to 2,000 characters.
- `GET /v1/workspaces/-/metrics` exposes Prometheus text metrics. It is hidden from the generated schema.

Missing or invalid credentials return `401`; a key scoped to a different workspace returns `403`; missing production configuration returns `503`. Every response carries an `X-Request-ID` header.

For setup and operational boundaries, see [PRODUCTION_WORKFLOW.md](PRODUCTION_WORKFLOW.md) and [STORAGE.md](STORAGE.md).
