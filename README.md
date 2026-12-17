# Aletheia AI

> **Etymology:** *Ἀλήθεια (Aletheia)* — Greek for truth, disclosure, and uncovering what is hidden.

Multi-tenant SaaS for automated debugging, safe reproduction, and evidence-backed root-cause investigation.

> **Core Promise:** Connect -> Detect -> Investigate -> Reproduce -> Verify -> Recommend. **Never modify the original codebase.**

See [BUILD_PLAN.md](./BUILD_PLAN.md) for the full 8-week execution plan, architecture diagrams, guardrails (`G1`–`G14`), and progress tracker.

## Repository Layout

```text
aletheia-ai/
├── apps/
│   ├── web/                  # Angular dashboard (E1)
│   ├── api/                  # NestJS product API + ingestion + workers (E1)
│   ├── intelligence/         # Python FastAPI analysis service (E2)
│   └── repro-worker/         # Isolated reproduction/experiment worker (E2)
├── shared/
│   └── api-schemas/          # OpenAPI + JSON Schemas, versioned (BOTH)
├── samples/
│   ├── demo-api/             # Sample app with injectable faults (BOTH)
│   └── sample-logs/          # Sample log files
├── infra/
│   ├── docker-compose.yml    # Local Postgres, Redis, services
│   └── deploy/               # Cloud deployment config
├── docs/                     # Threat model, runbooks, onboarding, limitations
├── eval/                     # Labelled scenarios and evaluation scripts (E2)
└── BUILD_PLAN.md             # Step-by-step MVP build plan
```

## Guardrails

All contributions must comply with Guardrails `G1`–`G14` in [BUILD_PLAN.md](./BUILD_PLAN.md#2-guardrails-mandatory-precautions-that-apply-to-every-phase):
- **Read-only guarantee (G1):** Zero write/commit/PR/deploy/rollback capability against customer repositories or production configs.
- **Tenant isolation (G2):** Every endpoint and table is strictly tenant-scoped.
- **Secrets & Redaction (G4, G5):** `.env` files are git-ignored; secrets and PII are redacted before persistence or LLM calls.
- **PRs & Branch Protection (G14):** All changes go through PRs and review; no direct pushes to `main`.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for branch naming, commit conventions, and PR review checklists.
