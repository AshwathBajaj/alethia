# Threat Model — Aletheia AI

> Reference: `BUILD_PLAN.md` Section 2 (Guardrails `G1`–`G14`) and Section 9 (Risk Register).

## Core Security Invariants

1. **Read-Only Guarantee (G1):** Aletheia AI never modifies customer repositories, configuration, or production systems.
2. **Strict Multi-Tenancy (G2):** Every table and endpoint enforces tenant boundaries from trusted auth context, never from client payloads.
3. **Secrets & Redaction (G4, G5):** Tokens, passwords, and PII are redacted prior to database storage and LLM prompting.
4. **Safe Reproduction Sandbox (G6, G7, G8):** Reproduction workers operate in isolated containers with allowlisted staging/test targets, safe HTTP methods by default, resource limits, and verified cleanup.
5. **LLM Containment (G9, G10):** Evidence is treated as untrusted data; the LLM has no direct infrastructure access and must cite valid stored evidence IDs.

*To be expanded during Phase 6 (`P6-T6` threat-model review) and Phase 8 (`P8-T10`).*
