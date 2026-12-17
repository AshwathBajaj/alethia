## Summary

<!-- Describe what this PR changes and reference the task ID from BUILD_PLAN.md (e.g., P1-T2). -->

- **Task ID:** `Px-Tx`
- **Owner:** `E1` / `E2` / `BOTH`

## Guardrails Checklist (G1–G14)

- [ ] **G1 (Read-Only):** No code path modifies customer repositories, production configs, or triggers commits/PRs/deploys/rollbacks.
- [ ] **G2 (Tenant Isolation):** All queries and endpoints are tenant-scoped; tenant ID is never trusted from request payloads.
- [ ] **G3 (Least Privilege):** Only read-only or minimal scoped credentials are requested/used.
- [ ] **G4 & G5 (Secrets & Redaction):** No secrets committed; secrets/PII are redacted before persistence or LLM prompts.
- [ ] **G6 & G7 (Allowlists & Safe Replay):** Targets are allowlisted staging/test only; safe methods enforced by default.
- [ ] **G14 (Tests & Review):** Unit/integration/contract tests added or updated and passing.

## Verification

- [ ] Tests run locally (`...`)
- [ ] `BUILD_PLAN.md` Section 11 Progress Tracker updated (if task completed)
