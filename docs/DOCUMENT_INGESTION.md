# Document ingestion

The workspace upload endpoint accepts `.txt`, `.pdf`, and `.docx` files. It checks that PDF and DOCX signatures match the filename extension, rejects empty or unsupported files, and limits uploads to 10 MiB and extracted text to 500,000 characters.

## Local request flow

With the PostgreSQL compose stack running and an API key configured for the target workspace, upload a document using multipart form data:

```bash
curl -X POST "http://127.0.0.1:8000/v1/workspaces/WORKSPACE_UUID/documents" \
  -H "X-API-Key: YOUR_LOCAL_API_KEY" \
  -F "file=@document.pdf"
```

The endpoint responds with `202 Accepted` and a job ID. Poll `GET /v1/workspaces/WORKSPACE_UUID/jobs/JOB_ID` with the same header to retrieve safe job status. Upload bytes are held for the background task and are not stored in job rows.

## Extraction limits

Text files are decoded using UTF-8 (including BOM), UTF-16, or Windows-1252. PDF text is extracted from selectable page text; image-only scans need OCR, which this project does not provide. DOCX extraction reads paragraphs and table cells. Layout, images, comments, and other embedded content are not preserved as evidence text.

## Production boundary

Treat uploads as untrusted. Put malware scanning and request-size limits at the ingress layer, restrict file types, and monitor worker capacity. The current workflow uses an in-process bounded worker pool; multi-instance deployments need a durable queue to avoid losing in-flight jobs during restarts. See [PRODUCTION_WORKFLOW.md](PRODUCTION_WORKFLOW.md).
