# Security and Responsible AI Policy

IRIS processes recruitment documents and produces AI-assisted candidate assessments. Security, privacy, and human oversight are therefore part of the product requirements, not optional additions.

## Reporting a vulnerability

Do not disclose security vulnerabilities in a public issue. Send a concise report to `contact@ali-hasanov.com` with:

- the affected component and version;
- clear reproduction steps;
- the potential impact;
- any suggested mitigation.

Avoid including real applicant documents, credentials, access tokens, or other personal data in the report. A sanitized proof of concept is preferred.

## Applicant data handling

- Treat CVs and extracted candidate data as confidential personal information.
- Keep uploaded documents in runtime storage; never commit them to Git.
- Collect only the information required for the active recruitment workflow.
- Apply explicit retention and deletion rules in deployed environments.
- Prevent document contents and personal identifiers from entering application logs.
- Restrict access according to role and operational need.

## Secrets and deployment

- Store API keys, database credentials, and Flask secrets in environment variables or a managed secret store.
- Never commit `.env` files or production credentials.
- Use HTTPS, secure cookies, least-privilege database accounts, and dependency scanning in production.
- Rotate any credential immediately if it may have been exposed.

## Responsible AI requirements

- AI-generated scores are decision support, not autonomous hiring decisions.
- A qualified human must review the source evidence and final recommendation.
- Evaluation criteria should be job-related, documented, and consistently applied.
- Model output should be tested for unsupported claims, instability, and disparate impact.
- Candidates should have a route to request correction or human review where applicable.

## Scope

This policy covers the current default branch and the latest documented deployment configuration. Archived experiments and unsupported forks may not receive fixes.
