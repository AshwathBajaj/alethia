# `@aletheia/api` — NestJS Product API, Ingestion & Workers (E1)

Platform backend for Aletheia AI:
- Auth, organizations, memberships, tenant authorization guards (G2)
- Event ingestion (`POST /api/v1/events`) with redaction before persistence (G5)
- Redis-backed job queue coordination
- Incident, investigation, and report APIs
- Audit logging for integrations and experiments (G11)
