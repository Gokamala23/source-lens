# Privacy and security notes

## Document handling

Pairwise `/v1/analyze` requests are processed in memory and are not persisted. The production workflow temporarily reads uploads for background extraction; raw bytes are not written to workflow job records, metrics, or logs. Persisted corpus records and reviewer feedback are workspace-scoped in PostgreSQL.

Do not send confidential or regulated documents to a deployment until its access controls, retention policy, backups, and operator access have been reviewed for that data. This repository does not provide a malware scanning service; place an appropriate scanner before accepting untrusted uploads.

## Credentials

`SOURCELENS_API_KEYS_JSON` maps API key strings to workspace UUIDs. Configure real keys through a secret manager and never commit them. Keys are digested when loaded and compared in constant time. A key authorizes only its configured workspace. `DATABASE_URL` should also be supplied through deployment secrets.

The values in `.env.example` and `docker-compose.yml` are local-only examples. Rotate them if a deployment has ever exposed them outside a development environment.

## Database boundaries

Repository queries include `workspace_id`; composite keys prevent cross-workspace references and PostgreSQL row-level security supplies another boundary for non-owner roles. Production database roles should not own protected tables or bypass row-level security. Review migrations and role grants before deployment.

## Logs and metrics

Request IDs are bounded and sanitized. Metrics count outcomes without document text. Keep labels low-cardinality and do not add user-provided document content, API keys, or personal identifiers to logs, metric labels, exception messages, or traces.

## Responsible review

Similarity may reflect quotation, citations, templates, or common phrases. A qualified reviewer must inspect the matched passages and context. Never use an automated score alone to penalize a writer or infer intent. See [MODEL_CARD.md](../MODEL_CARD.md).
