# `aletheia-repro-worker` — Isolated Reproduction Worker (E2)

Isolated container worker for safe API replay and controlled experiments:
- Enforces CPU, memory, and execution time limits (G8)
- Restricted network egress to allowlisted staging/test targets only (G6, G7)
- Ephemeral credentials and verified post-run cleanup
- Zero shared permissions with the main product API
