# Shared API Schemas (`shared/api-schemas/`)

Versioned OpenAPI specifications and JSON Schemas shared between `apps/api` (E1) and `apps/intelligence` (E2).

> **Rule (Section 0.4):** Never invent request, response, or event payloads independently. Propose all contract additions or changes here via PR first (`P1-T2`).

Planned v1 contracts:
- `v1/normalized-event.schema.json` (Appendix A)
- `v1/incident.schema.json`
- `v1/hypothesis.schema.json` (Appendix B)
- `v1/openapi.yaml` (internal & public endpoints)
