# Cloud Deployment Config (`infra/deploy/`)

Deployment manifests and container configurations for Phase 8 (`P8-T3`):
- Separate containers for Angular (`apps/web`), NestJS (`apps/api`), Python (`apps/intelligence`), and background workers
- Isolated network pool for `apps/repro-worker` (Guardrail G8)
- Managed PostgreSQL and Redis configuration
