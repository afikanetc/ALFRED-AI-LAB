---
name: backend-development
description: Build reliable backend services, APIs, data models, authentication and background jobs.
---

# Backend Development

## Process
1. Identify service boundaries, API consumers, data sensitivity and expected load.
2. Define request/response schemas, status codes and versioning strategy.
3. Design normalized data models, indexes, constraints and migrations.
4. Implement authentication, authorization, input validation and rate limiting.
5. Add timeouts, retries with backoff, idempotency and structured logs.
6. Add health checks, metrics, tracing and backup/restore procedures.
7. Test normal, boundary, concurrency and failure cases.

## Rules
- Never expose secrets or sensitive data in logs.
- Do not rely on frontend validation for security.
- Avoid unbounded queries, unbounded retries and silent exception swallowing.
