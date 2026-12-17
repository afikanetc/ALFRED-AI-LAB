---
name: security-review
description: Review application code, dependencies, configuration and deployment for common security risks.
---

# Security Review

## Review checklist
- Secrets, tokens, private keys and credentials are absent from source control and logs.
- Authentication and authorization are enforced server-side and deny by default.
- Inputs are validated; outputs are safely encoded; database access is parameterized.
- CORS, CSRF, SSRF, XSS, injection and path traversal risks are considered where relevant.
- Dependencies and install scripts are reviewed; versions are pinned where practical.
- File uploads, webhooks, payment callbacks and background jobs are validated.
- Rate limits, abuse controls, backups, monitoring and incident response are documented.

## Reporting
For each finding, state severity, affected component, evidence, impact, remediation and verification. Do not claim a system is secure based only on a checklist.
