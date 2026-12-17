# Contributing to Aletheia AI

## Workflow & Branch Protection (Guardrail G14)

- **Never push directly to `main`.** Configure GitHub Branch Protection on `main` to require:
  - Pull Request before merging (at least 1 approval from the peer engineer)
  - Passing CI status checks (secret scan, contract checks, unit/integration tests)
  - Linear or clean history; no force pushes
- Branch naming convention: `<type>/<task-id>-<short-description>`
  - Example: `feat/P1-T2-normalized-event-schema`
  - Example: `fix/P2-T2-tenant-guard`
  - Example: `chore/P1-T1-repo-scaffold`

## Commit Conventions

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <short summary>
```

Allowed types:
- `feat`: New feature or task implementation
- `fix`: Bug fix
- `docs`: Documentation changes
- `chore`: Build, tooling, scaffolding, CI
- `refactor`: Code refactoring without behavior change
- `test`: Adding or updating tests
- `ci`: CI/CD workflow changes
- `security`: Guardrail, redaction, or isolation improvements

Recommended scopes: `web`, `api`, `intelligence`, `repro-worker`, `schemas`, `infra`, `samples`, `eval`, `docs`.

Example:
```text
feat(schemas): add v1 normalized event and incident schemas (P1-T2)
```

## Ownership & Contracts

- Tasks in `BUILD_PLAN.md` are owned by `E1` (Platform/SaaS), `E2` (Intelligence/Debugging), or `BOTH`.
- Never invent request/response/event payloads independently. Propose contract changes in `shared/api-schemas/` first via PR.
- Every PR must complete the Guardrail checklist in `.github/PULL_REQUEST_TEMPLATE.md`.
