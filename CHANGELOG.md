# Changelog

## Unreleased

- New `list_file_jobs(limit:, status:, cursor:)` for `GET /v1/verify/file`: one page of file jobs, newest first, with `items`, `has_more` and `next_cursor`.
- `get_file_job_status` accepts a `timeout` of 0-90 seconds (was 0-300). The server returns as soon as the job is completed, completed_with_warning, failed, cancelled or paused; the status includes `file_name`.
- `create_webhook` documents the `domain_search.completed` and `domain_search.batch_completed` events.

## 1.0.1

- `WebhookSignature.valid?` returns false for an empty secret instead of checking against an empty key.
- Drop the RubyGems MFA requirement from the gemspec metadata.

## 1.0.0

First release.

- `BillionVerify::Client` covering every operation of the BillionVerify API: single and batch verification, the free disposable check, file verification (upload, status, long polling, results download, resume), credits, webhooks, domain search and batch domain search, and the health check.
- Typed errors (`AuthenticationError`, `ValidationError`, `InsufficientCreditsError`, `NotFoundError`, `RateLimitError`, `TimeoutError`, `NetworkError`) under `BillionVerify::Error`.
- Retries for 429, 500, 502 and 503 responses, honouring `Retry-After`.
- `BillionVerify::WebhookSignature.valid?` for verifying webhook deliveries.
- Result files are downloaded without sending the API key to the storage host.
