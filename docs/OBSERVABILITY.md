# Observability

The service adds an `X-Request-ID` response header to support request correlation. A supplied ID is accepted only when it is at most 64 alphanumeric, dash, underscore, or period characters; otherwise the service generates a UUID.

The authenticated workflow exposes Prometheus text metrics at `GET /v1/workspaces/-/metrics`. The route is omitted from the generated OpenAPI schema. Counters are held in process memory, so they reset on restart and are not shared between replicas.

The current metric registry emits counters with the `sourcelens_` prefix. Keep labels bounded and avoid labels derived from document text, API keys, or user identifiers. Metrics should describe outcomes and operational behavior without recording document contents.

The workflow rate limiter allows up to 60 requests per workspace per 60-second window by default. It is also process-local; a multi-replica deployment needs a shared limiter if a global per-workspace limit is required.

For production, export metrics to a protected monitoring system, alert on worker failures and database health, and define retention and access controls for logs and telemetry. Do not assume the in-process counters provide durable audit history.
