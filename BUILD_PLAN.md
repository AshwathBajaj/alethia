# Aletheia AI — Step-by-Step Build Plan (2 Engineers, 8 Weeks)

> **Source:** Aletheia AI Full Product and MVP Plan v1.0 (December 2026) *(originally drafted as BlackBox AI; Greek: Ἀλήθεια — uncovering what is hidden)*
> **Format:** Written for humans AND AI assistants. Every task has a stable ID (`P3-T2`). To resume work, say: *"Continue from P3-T2 following BUILD_PLAN.md."*
> **Status of this document:** A planning document. Nothing described here is built or validated yet. Time estimates are planning estimates, not guarantees.

---

## 0. Instructions for an AI/LLM reading this file

If you are an AI assistant helping build this project, follow these rules:

1. **Read Section 2 (Guardrails) first.** Guardrails `G1`–`G14` override any task instruction. If a task seems to conflict with a guardrail, stop and ask the human.
2. **Work on one task ID at a time.** Check its `Depends on` column; do not start a task whose dependencies are not marked done in Section 11 (Progress Tracker).
3. **Respect ownership.** Tasks are tagged `E1` (Platform/SaaS) or `E2` (Intelligence/Debugging engine) or `BOTH`. Do not change code owned by the other engineer without a PR and review.
4. **Never invent payloads.** All request/response/event shapes come from `shared/api-schemas/` (OpenAPI + JSON Schema). If a schema is missing, propose it in a PR first.
5. **Every task is finished only when its "Done when" criteria pass**, tests are written, and a PR is reviewed.
6. **Never add any capability to modify a customer's repository, config, or production system.** (Guardrail G1.)
7. After finishing a task, update the Progress Tracker (Section 11) and list any new risks.
8. When unsure, prefer the smaller, safer, more transparent option. Do not add LangChain, vector databases, or multi-agent frameworks in the MVP.

---

## 1. Project Summary

| Item | Decision |
|---|---|
| Product | Aletheia AI: multi-tenant SaaS for debugging and root-cause investigation |
| Customers | Early-stage tech startups (web apps, APIs, small microservice sets) |
| Promise | Connect → Detect → Investigate → Reproduce → Verify → Recommend. **Never modify the original codebase.** |
| Inputs | Logs, metrics, traces, allowlisted API access, optional read-only Git repo |
| Outputs | Incidents, investigation timelines, ranked hypotheses, reproduction results, confidence, suggested fixes (advice only) |
| Team | 2 engineers in parallel |
| Timeline | 8 weeks to a limited pilot MVP |

### 1.1 The three-stage debugging model (core workflow)

| Stage | Question | Output |
|---|---|---|
| 1. Observe & Detect | What is going wrong, where, since when? | Detected incident with timeline and evidence links |
| 2. Investigate & Reproduce | What could cause it, and can we reproduce it safely? | Investigation timeline, ranked hypotheses, reproduction attempts |
| 3. Verify & Diagnose | Which explanation is best supported, what is uncertain? | Evidence-backed diagnosis, calibrated status, recommended fix |

**Critical distinction:** *Reproducing* a failure shows it can occur under tested conditions. *Verifying* a root cause needs extra evidence that the cause explains the failure. The system must keep these separate and may legitimately end as **inconclusive**.

### 1.2 Out of scope for MVP

- Automatic edits, commits, PRs, deployments, rollbacks, or production remediation
- Unrestricted shell access to customer infrastructure
- Unrestricted production replay or destructive HTTP methods
- Enterprise SSO, complex billing, multi-region, custom retention tiers
- General-purpose code assistant; replacement for full observability platforms
- Vector database, LangChain/LangGraph, multi-agent frameworks (add only when a demonstrated need exists)

---

## 2. Guardrails (Mandatory Precautions That Apply to Every Phase)

| ID | Guardrail | How to check it |
|---|---|---|
| G1 | Customer code and production config are **never modified**. No write/push/admin scopes. No commit, PR, deploy, or rollback code path exists. | Code search for write operations; PR checklist |
| G2 | Every table and API endpoint is **tenant-scoped**. Tenant IDs are assigned or validated by the trusted backend, never trusted from the payload. | Tenant isolation tests |
| G3 | **Least privilege.** Read-only credentials only; never request broad admin credentials. | Integration scope review |
| G4 | **Secrets** are encrypted at rest and in transit, and never appear in logs, LLM prompts, or error messages. | Secret-leak tests, log review |
| G5 | **Redact** tokens, passwords, personal data and sensitive fields *before* storage or LLM use. | Redaction unit tests |
| G6 | **Explicit allowlists** for API targets, repo paths, and browser URLs. Default deny. | Policy unit tests |
| G7 | Replay uses **safe methods by default** (GET/HEAD), sanitized payloads, rate limits, and staging/test targets only. No payments, emails, or account changes. | Replay policy tests |
| G8 | Reproduction workers are **isolated**: CPU/memory/time limits, restricted network egress, restricted filesystem, ephemeral credentials, cleanup verified. | Sandbox tests |
| G9 | The **LLM never** accesses infrastructure directly, executes arbitrary commands, or bypasses the permissions layer. It sees curated evidence only. | Architecture review |
| G10 | The LLM must **cite evidence IDs** and must never invent logs, traces, code behavior or test results. A cause is never "verified" just because an LLM says so. | Output validators |
| G11 | **Audit log** every privileged integration action and experiment. | Audit tests |
| G12 | Define **retention, deletion and backup** policy before any external pilot customer is onboarded. | Pre-pilot gate (P8) |
| G13 | Do **not claim compliance certifications** (SOC 2, ISO, etc.) until independently achieved. | Marketing/doc review |
| G14 | Use **PRs, code review, and tests** for every change. No direct pushes to `main`. | Branch protection |

---

## 3. Team Roles

### Engineer 1 (E1): Platform & SaaS

- Angular dashboard and customer experience
- NestJS product API: auth, organizations, roles, application registry
- PostgreSQL schema for product entities and tenant boundaries
- Integration setup (telemetry, APIs, optional read-only Git)
- Ingestion endpoints, job coordination, report APIs
- Cloud deployment and SaaS operations (with E2)

### Engineer 2 (E2): AI/ML & Debugging Engine

- Python/FastAPI intelligence service
- Log parsing, normalization, error grouping, metric aggregation
- Baselines and anomaly detection, incident signals
- Correlation, service context, hypothesis ranking
- OpenAI integration (structured, evidence-based)
- API reproduction and experiment workers (Playwright if time permits)
- Evaluation datasets and metrics

### Shared (BOTH)

- Architecture decisions and API contracts
- Security threat modelling and read-only guarantees
- Integration tests and sample application
- Code review, documentation, release planning, pilot feedback

### Working agreement

| Cadence | Practice |
|---|---|
| Daily | 10–15 min sync: progress, blockers, interface changes, handoffs |
| Twice weekly | Merge latest branches, run contract and integration tests |
| Weekly | Demo a working increment against the phase gate |
| Every change | PR + review + tests + clear owner |
| Contracts | Version in `shared/api-schemas/`; never invent payloads independently |

---

## 4. Tech Stack and Repository Layout

| Layer | Technology | Owner |
|---|---|---|
| Customer UI | Angular | E1 |
| Product API | NestJS (Node.js) | E1 |
| Intelligence service | Python + FastAPI (Pandas, NumPy, Scikit-learn) | E2 |
| LLM reasoning | OpenAI API (structured outputs, tool calling) | E2 |
| Database | PostgreSQL | E1 |
| Queue | Redis-backed queue (not a system of record) | E1 |
| Telemetry standard | OpenTelemetry-compatible + simple structured-log path | BOTH |
| Isolation | Docker workers | E2 (+E1 for deploy) |
| Browser automation | Playwright (limited, optional) | E2 |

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
└── BUILD_PLAN.md             # This file
```

---

## 5. Flowcharts

### 5.1 Overall project flow (build order)

```mermaid
flowchart TD
    A["P1 Week 1: Scaffold, contracts, first event to incident"] --> B["P2 Week 2: Auth, tenancy, ingestion, grouping"]
    B --> C["P3 Week 3: Telemetry config, baselines, anomaly detection"]
    C --> D["P4 Week 4: Incident APIs and UI, correlation, hypothesis scoring v1"]
    D --> E["P5 Week 5: LLM hypotheses, report APIs, timeline UI"]
    E --> F["P6 Week 6: API integration, credentials, safe reproduction"]
    F --> G["P7 Week 7: Diagnosis UI, controlled experiments, optional Git and Playwright"]
    G --> H["P8 Week 8: Hardening, security tests, deploy, evaluation, pilot"]
    H --> I{"Pilot gate passed?"}
    I -- Yes --> J["Onboard design-partner startups"]
    I -- No --> K["Fix gaps, re-run gate checklist"]
    K --> H
```

### 5.2 Product workflow (three stages)

```mermaid
flowchart LR
    subgraph S1["Stage 1: Observe and Detect"]
        T1["Receive logs, metrics, traces"] --> T2["Validate, redact, normalize"]
        T2 --> T3["Baselines and anomaly rules"]
        T3 --> T4["Group similar errors"]
        T4 --> T5["Create deduplicated incident"]
    end
    subgraph S2["Stage 2: Investigate and Reproduce"]
        U1["Collect evidence bundle"] --> U2["Correlate by trace, time, service"]
        U2 --> U3["Optional read-only code context"]
        U3 --> U4["Generate and rank hypotheses"]
        U4 --> U5["Choose reproduction method"]
        U5 --> U6["Run safe reproduction and record it"]
    end
    subgraph S3["Stage 3: Verify and Diagnose"]
        V1["Compare failure vs reproduction"] --> V2["Controlled test: change one condition"]
        V2 --> V3["Reject or downgrade contradicted hypotheses"]
        V3 --> V4["Assign calibrated status"]
        V4 --> V5["Report with evidence, confidence, next steps"]
    end
    S1 --> S2 --> S3
```

### 5.3 System architecture

```mermaid
flowchart TD
    CUST["Customer app and telemetry"] -->|"HTTPS events"| ING["NestJS Ingestion: validate, redact, normalize"]
    UI["Angular Dashboard"] --> API["NestJS Product API"]
    API --> DB[("PostgreSQL")]
    ING --> Q[("Redis Queue")]
    ING --> DB
    Q --> WK["NestJS Workers"]
    WK -->|"internal API"| PY["Python FastAPI Intelligence Service"]
    PY --> LLM["OpenAI API via controlled orchestrator"]
    PY --> DB
    WK --> POL["Policy Orchestrator: allowlists, timeouts, quotas, audit"]
    POL --> RW["Reproduction Workers: Docker, restricted network"]
    RW --> STG["Customer staging or test target only"]
    API -.->|"optional read-only"| GIT["Customer Git repo"]
```

### 5.4 Incident lifecycle

```mermaid
stateDiagram-v2
    [*] --> Detected
    Detected --> Triaging
    Triaging --> Investigating
    Investigating --> ReproductionAttempted
    ReproductionAttempted --> VerifiedInTest
    ReproductionAttempted --> StronglySupported
    ReproductionAttempted --> Inconclusive
    ReproductionAttempted --> NotReproduced
    Investigating --> Inconclusive
    VerifiedInTest --> ClosedReviewed
    StronglySupported --> ClosedReviewed
    Inconclusive --> ClosedReviewed
    NotReproduced --> ClosedReviewed
    ClosedReviewed --> [*]
```

### 5.5 Safe reproduction decision flow

```mermaid
flowchart TD
    A["Reproduction requested"] --> B{"Target environment authorized by customer?"}
    B -- No --> X["BLOCK: log to audit, report as limitation"]
    B -- Yes --> C{"Target is staging or test, not production?"}
    C -- No --> X
    C -- Yes --> D{"Endpoint on allowlist?"}
    D -- No --> X
    D -- Yes --> E{"Method safe, or explicitly approved?"}
    E -- No --> X
    E -- Yes --> F["Sanitize payload, apply rate limit, use ephemeral credentials"]
    F --> G["Run in isolated container with CPU, memory, time, network limits"]
    G --> H["Record inputs, environment, timestamps, outputs"]
    H --> I["Destroy environment, revoke credentials, verify cleanup"]
    I --> J{"Failure recreated?"}
    J -- Yes --> K["Status: reproduced under tested conditions"]
    J -- No --> L["Status: not reproduced, which does not prove absence"]
    K --> M["Run controlled single-variable experiment to verify cause"]
```

### 5.6 Task dependency map (critical path)

```mermaid
flowchart LR
    C1["P1: Shared schemas"] --> C2["P2: Ingestion with tenancy"]
    C1 --> C3["P2: Parser and grouping"]
    C2 --> C4["P3: Worker pipeline"]
    C3 --> C5["P3: Anomaly detection"]
    C4 --> C6["P4: Incident APIs"]
    C5 --> C6
    C6 --> C7["P5: LLM hypotheses and report"]
    C7 --> C8["P6: Safe API reproduction"]
    C8 --> C9["P7: Verification statuses and experiments"]
    C9 --> C10["P8: Hardening and pilot"]
```

### 5.7 Timeline

```mermaid
gantt
    title Aletheia AI MVP timeline (shift start date as needed)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Platform (E1)
    P1 Scaffold and ingest        :e1a, 2026-12-21, 7d
    P2 Auth and tenancy           :e1b, after e1a, 7d
    P3 Telemetry config and worker:e1c, after e1b, 7d
    P4 Incident APIs and UI       :e1d, after e1c, 7d
    P5 Report APIs and timeline   :e1e, after e1d, 7d
    P6 Integrations and audit     :e1f, after e1e, 7d
    P7 Diagnosis UI and Git       :e1g, after e1f, 7d
    P8 Hardening and deploy       :e1h, after e1g, 7d
    section Intelligence (E2)
    P1 Parser and normalized model:e2a, 2026-12-21, 7d
    P2 Grouping and rules         :e2b, after e2a, 7d
    P3 Baselines and anomalies    :e2c, after e2b, 7d
    P4 Correlation and scoring    :e2d, after e2c, 7d
    P5 LLM hypotheses             :e2e, after e2d, 7d
    P6 Safe API reproduction      :e2f, after e2e, 7d
    P7 Experiments and statuses   :e2g, after e2f, 7d
    P8 Evaluation and tuning      :e2h, after e2g, 7d
```

---

## 6. Phase-by-Phase Plan

**Legend:** `E1` = Platform, `E2` = Intelligence, `BOTH` = joint. Task IDs: `P<phase>-T<number>`. Each phase ends with a **Gate**; do not start the next phase until the gate passes.

**Priority rule if time runs short:** protect telemetry ingestion, detection, investigation, and API reproduction. Cut browser automation and Git indexing first.

---

### PHASE 1 (Week 1): Scaffold, Contracts, First Event to First Incident

**Goal:** Both engineers share one contract; a sample error becomes a persisted, retrievable incident.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P1-T1 | BOTH | Create monorepo (layout in Section 4), branch protection, PR template, commit conventions | none | Repo exists; direct push to `main` blocked |
| P1-T2 | BOTH | Agree and commit v1 **normalized event schema** and **incident schema** in `shared/api-schemas/` | P1-T1 | Both engineers approve a PR containing the schemas |
| P1-T3 | E1 | NestJS skeleton and health endpoint | P1-T1 | `GET /health` returns OK |
| P1-T4 | E2 | FastAPI skeleton and health endpoint | P1-T1 | `GET /health` returns OK |
| P1-T5 | E1 | Docker Compose with local PostgreSQL + Redis | P1-T1 | `docker compose up` starts all services |
| P1-T6 | BOTH | Sample demo API with a toggleable fault, and one sample log file | P1-T1 | Demo API emits known error logs on demand |
| P1-T7 | E2 | Log parser converts sample logs into normalized events | P1-T2, P1-T6 | Unit tests pass on sample logs |
| P1-T8 | E1 | Protected ingestion endpoint `POST /api/v1/events`: validate, check tenant/app identity, store or queue | P1-T2, P1-T5 | Valid event accepted; invalid or wrong-tenant rejected |
| P1-T9 | BOTH | Connect NestJS to Python via internal `POST /internal/v1/analyze` using the contract | P1-T4, P1-T8 | Event round-trips and Python returns classification |
| P1-T10 | E2 | Simple error-count / status-code threshold detection | P1-T7 | Known failure flagged |
| P1-T11 | E1 | Persist an incident and expose `GET /api/v1/incidents` (and minimal screen or API response) | P1-T9, P1-T10 | Incident retrievable through API |
| P1-T12 | BOTH | Integration test: event to incident | P1-T11 | Test passes in CI |

**Precautions for Phase 1**
- [ ] No endpoint accepts a tenant ID from the payload without backend validation (G2).
- [ ] Sample data contains **no real customer data or real secrets**.
- [ ] `.env` files are git-ignored; a secret scanner runs in CI (G4).
- [ ] Confirm **no code-modification capability** exists anywhere in the workflow (G1).

**Gate P1 (Week 1 Definition of Done)**
- [ ] NestJS, Python, PostgreSQL, Redis run locally
- [ ] Both engineers use the same versioned schema
- [ ] Sample event is accepted, validated, linked to the correct tenant/app
- [ ] Python parses and classifies the event
- [ ] A known error creates a persisted incident, retrievable via API/screen
- [ ] Integration test passes

---

### PHASE 2 (Week 2): Authentication, Tenancy, Ingestion, Error Grouping

**Goal:** Real tenant-isolated ingestion with deduplicated incidents.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P2-T1 | E1 | Authentication (signup/login), organizations, memberships, roles | P1 gate | A user can create and access a workspace |
| P2-T2 | E1 | Tenant authorization guard applied to **every** endpoint | P2-T1 | Cross-tenant access returns 403/404 in tests |
| P2-T3 | E1 | Ingestion hardening: batch support, event IDs / dedup keys (idempotency), payload size limits, rate limits | P1-T8 | Replaying the same batch creates no duplicates |
| P2-T4 | E1 | Redaction step in ingestion before persistence | P1-T2 | Test secrets/PII never reach the DB |
| P2-T5 | E1 | Event persistence and queue enqueue | P2-T3 | Batch stored and queued |
| P2-T6 | E2 | Error classification and **grouping** of similar errors (signature/fingerprint) | P1-T7 | N similar log lines produce 1 group |
| P2-T7 | E2 | Time-window aggregation | P2-T6 | Counts per window correct in tests |
| P2-T8 | E2 | Simple anomaly rules (thresholds) | P2-T7 | Rule fires on test data |
| P2-T9 | BOTH | Ingest a batch and create a **deduplicated** test incident | P2-T5, P2-T8 | One incident per distinct failure |

**Precautions for Phase 2**
- [ ] Write **tenant isolation tests now**, not at the end (G2).
- [ ] Passwords hashed with a standard, well-maintained algorithm; never log credentials (G4).
- [ ] Reject oversized or malformed payloads (basic abuse protection).
- [ ] Redaction covers tokens, passwords, emails, auth headers, and common key patterns (G5).

**Gate P2**
- [ ] Two test tenants cannot read each other's data (automated test)
- [ ] Duplicate batches do not create duplicate events/incidents
- [ ] Redaction tests pass
- [ ] Grouping reduces repeated errors to one incident

---

### PHASE 3 (Week 3): Telemetry Configuration, Baselines, Anomaly Detection

**Goal:** Detect a known anomaly from ingested telemetry.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P3-T1 | E1 | Application and service management APIs (`POST /api/v1/applications`, services, environments) | P2 gate | Apps/services created per tenant |
| P3-T2 | E1 | Telemetry configuration: ingestion keys per app, OpenTelemetry/exporter docs, structured-log path | P3-T1 | A sample app can send telemetry using the docs |
| P3-T3 | E1 | Background worker pipeline (consume queue, call Python, retry transient failures, dead-letter on repeated failure) | P2-T5 | Failed job lands in dead-letter, not lost |
| P3-T4 | E2 | Metric ingestion support (at least one useful metric format) | P1-T2 | Metrics normalized and aggregated |
| P3-T5 | E2 | Per-service baselines (latency, error rate, throughput) using statistical methods first | P3-T4 | Baseline computed on sample data |
| P3-T6 | E2 | Latency and error-rate anomaly detection (Isolation Forest only if justified over simple stats) | P3-T5 | Known injected anomaly detected |
| P3-T7 | E2 | Incident signal payload (symptoms, window, affected service, supporting signals, severity) | P3-T6 | Payload matches schema |
| P3-T8 | BOTH | Detect a known test anomaly end-to-end from ingested telemetry | P3-T3, P3-T7 | Incident created with correct window and service |

**Precautions for Phase 3**
- [ ] Ingestion keys are scoped per app, revocable, and stored hashed/encrypted (G3, G4).
- [ ] Queue is **not** the system of record; persist before enqueue (architecture principle).
- [ ] Start building the **labelled evaluation scenarios** (including *negative* windows with no fault) for later false-positive measurement.

**Gate P3**
- [ ] Injected fault detected; normal traffic does not trigger it in at least one negative scenario
- [ ] Queue failures are retried and dead-lettered, not silently dropped

---

### PHASE 4 (Week 4): Incident APIs and UI, Correlation, Hypothesis Scoring v1

**Goal:** An incident opens an investigation with ranked candidate causes.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P4-T1 | E1 | Incident APIs: list and detail (`GET /api/v1/incidents`, `/{id}`), tenant-scoped | P3 gate | Returns only tenant's incidents |
| P4-T2 | E1 | Incident list and detail UI in Angular | P4-T1 | User sees incident, symptoms, window, evidence summary |
| P4-T3 | E1 | Investigation record storage (investigations, hypotheses, evidence references) | P3 gate | Records persist with workflow version |
| P4-T4 | E2 | Evidence retrieval: bounded evidence bundle around incident time | P3-T7 | Bundle size capped and deterministic |
| P4-T5 | E2 | Correlation by time, trace/request ID, service relationship, error signature | P4-T4 | Related events linked in tests |
| P4-T6 | E2 | **Hypothesis record** structure (see Appendix B) | P1-T2 | Schema committed |
| P4-T7 | E2 | Hypothesis scoring v1: explainable features (temporal alignment, trace position, dependency, error similarity, metric correlation, reproducibility) | P4-T5, P4-T6 | Each score shows *why* and preserves counter-evidence |
| P4-T8 | BOTH | Incident opens an investigation via `POST /internal/v1/investigations`, returns ranked candidates | P4-T3, P4-T7 | Ranked hypotheses stored and visible |

**Precautions for Phase 4**
- [ ] Evidence bundles are **minimized** (only what the investigation needs) (data minimization).
- [ ] Scoring must be explainable; no black-box ranking (Section 8 of the source plan).
- [ ] Counter-evidence is stored, not discarded.

**Gate P4**
- [ ] Controlled incident yields ranked hypotheses with visible reasons
- [ ] Contract tests between NestJS and Python pass

---

### PHASE 5 (Week 5): LLM Hypotheses, Report APIs, Timeline UI

**Goal:** An AI report explains a controlled incident using cited evidence IDs.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P5-T1 | E2 | OpenAI integration with **structured outputs**; bounded prompts; prompt and response logging (redacted) | P4 gate | Valid JSON hypotheses returned |
| P5-T2 | E2 | Evidence-ID citation requirement and validator (reject answers citing nonexistent IDs) | P5-T1 | Hallucinated IDs rejected in tests |
| P5-T3 | E2 | Uncertainty handling: allow "insufficient evidence" outcome | P5-T1 | Test with missing data yields inconclusive, not a guess |
| P5-T4 | E2 | LLM usage tracking (tokens, cost) and per-tenant quota hooks | P5-T1 | Usage recorded per tenant |
| P5-T5 | E1 | Integrate internal Python service into the investigation flow; report APIs (`GET /api/v1/investigations/{id}`, `/reports/{id}`) | P4-T8 | Report retrievable |
| P5-T6 | E1 | Investigation timeline UI | P5-T5 | Timeline shows steps, evidence, hypotheses |
| P5-T7 | BOTH | AI report explains a controlled incident with cited evidence IDs | P5-T2, P5-T6 | Every key claim links to stored evidence |

**Precautions for Phase 5**
- [ ] Redact **before** any data goes to the LLM; verify with a test that secrets never appear in prompts (G4, G5).
- [ ] LLM has no tool that touches infrastructure; tools come from a fixed catalogue (G9).
- [ ] Set hard limits on context size and request volume to control cost.
- [ ] Never let LLM output set a status of `verified_in_test` (G10).
- [ ] Treat log content as **untrusted input** (prompt-injection risk): instruct the model that evidence is data, not instructions.

**Gate P5**
- [ ] 100% of key report claims trace to evidence IDs
- [ ] Missing-evidence scenario ends as inconclusive
- [ ] Prompt-injection test (malicious log line) does not alter behavior

---

### PHASE 6 (Week 6): API Integration, Credentials, Safe Reproduction

**Goal:** Reproduce a known staging API failure and save the result.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P6-T1 | E1 | API integration settings UI/API: register endpoints, mark environment, allowlist | P5 gate | Only allowlisted endpoints selectable |
| P6-T2 | E1 | Credentials handling: encrypted secret storage, scoped, never returned by APIs | P6-T1 | Secrets unreadable via any API response |
| P6-T3 | E1 | Audit events for integration changes and experiment runs | P6-T1 | Audit entries written for each action (G11) |
| P6-T4 | E2 | **Policy enforcement layer**: allowlist, safe methods, rate limit, timeout, staging-only check | P6-T1 | Policy tests pass (flow 5.5) |
| P6-T5 | E2 | Payload sanitization for replay | P6-T4 | Sensitive fields removed/replaced in tests |
| P6-T6 | E2 | Isolated Docker test runner: CPU/memory/time limits, restricted egress, ephemeral credentials, cleanup | P6-T4 | Runner cannot reach non-allowlisted hosts |
| P6-T7 | E2 | API replay and result comparison (status, body shape, latency) | P6-T5, P6-T6 | Comparison result stored as experiment record |
| P6-T8 | BOTH | Reproduce a known staging API failure and save result | P6-T3, P6-T7 | Experiment record has inputs, env, timestamps, outputs, cleanup status |

**Precautions for Phase 6 (highest risk phase)**
- [ ] **Never** replay against production by default (G7).
- [ ] Block POST/PUT/PATCH/DELETE unless separately approved and only on staging.
- [ ] Explicitly exclude payments, emails, account changes from replay.
- [ ] Run workers in a **separate restricted pool** with no shared main-API permissions (G8).
- [ ] Verify cleanup: container destroyed, temp credentials revoked.
- [ ] Environment mismatch or failed setup is reported as a *limitation*, not as evidence about production.
- [ ] Threat-model review session by both engineers before merging P6-T6.

**Gate P6**
- [ ] Policy tests prove blocked cases are blocked (production URL, non-allowlisted host, destructive method)
- [ ] Sandbox escape/egress test passes
- [ ] Every run has an audit record and cleanup confirmation

---

### PHASE 7 (Week 7): Diagnosis UI, Controlled Experiments, Optional Git and Playwright

**Goal:** All three debugging stages work end to end.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P7-T1 | E2 | Controlled experiment workflow: change **one condition at a time** in a disposable environment | P6 gate | Experiment compares baseline vs changed run |
| P7-T2 | E2 | Verification status logic: `verified_in_test`, `strongly_supported`, `plausible`, `inconclusive`, `not_reproduced` (set by deterministic rules plus evidence, not LLM alone) | P7-T1 | Status rules unit-tested |
| P7-T3 | E2 | Hypothesis downgrade/reject when contradicted | P7-T2 | Contradicted hypothesis lowered in test |
| P7-T4 | E1 | Diagnosis/report UI: symptom, impact, timeline, root cause, supporting and contradicting evidence, experiments, confidence, next steps, limitations | P5-T5 | Full report page renders |
| P7-T5 | E1 | **Optional** read-only Git integration (metadata + content, no write scopes) | P6-T2 | Repo inspected read-only; write scopes refused |
| P7-T6 | E2 | Use code context in hypotheses (only if P7-T5 done) | P7-T5 | Hypotheses reference relevant files/functions |
| P7-T7 | E2 | **Optional** one Playwright flow against an authorized staging URL | P6-T6 | Console/network evidence captured |
| P7-T8 | E1 | Pilot onboarding flow (workspace, app, telemetry, API) | P7-T4 | New user completes setup with docs |
| P7-T9 | BOTH | Run all three stages end to end on the demo app | P7-T2, P7-T4 | Report correctly identifies injected fault or states evidence is insufficient |

**Precautions for Phase 7**
- [ ] Suggested fixes are shown as **advice or patch text only; never applied** (G1).
- [ ] If an experiment needs a code change, it happens only in a **disposable copy** with explicit customer authorization; the original repo is untouched.
- [ ] Git token must be read-only; reject tokens with write/admin scope at connection time (G3).
- [ ] Playwright limited to approved domains; no unrestricted browsing (G6).
- [ ] Report clearly separates "reproduced" from "verified."

**Gate P7**
- [ ] Full demo scenario passes all three stages
- [ ] Report distinguishes reproduction from verification
- [ ] No code path modifies a customer repo (code search + test)

---

### PHASE 8 (Week 8): Hardening, Security Tests, Deployment, Evaluation, Pilot

**Goal:** Release a limited pilot MVP with measured results and known limitations.

| ID | Owner | Task | Depends on | Done when |
|---|---|---|---|---|
| P8-T1 | E1 | Tenant isolation test suite (full coverage of all endpoints) | P7 gate | Suite passes in CI |
| P8-T2 | BOTH | Security tests: secret redaction, credential scope, URL allowlists, replay restrictions | P7 gate | Suite passes in CI |
| P8-T3 | E1 | Deployment: separate containers for Angular, NestJS, Python, workers, restricted repro pool; managed Postgres/Redis | P7 gate | Demo environment live |
| P8-T4 | E1 | Backups and a **tested restore**; retention policy; customer deletion workflow | P8-T3 | Restore verified; deletion removes tenant data |
| P8-T5 | E1 | Ops: health checks, retries, dead-letter review, monitoring (ingestion lag, failed jobs, LLM cost/errors, repro failures, latency), alerts | P8-T3 | Dashboards/alerts exist |
| P8-T6 | BOTH | Cost control: per-tenant quotas, rate limits, bounded context, LLM usage tracking | P5-T4 | Quota enforced in test |
| P8-T7 | E2 | Evaluation run on labelled dataset; false-positive analysis; per-scenario-type results | P3 scenarios | Metrics table filled (Section 8) |
| P8-T8 | E2 | Investigation improvements based on evaluation | P8-T7 | Re-run shows no regression |
| P8-T9 | BOTH | Documentation: onboarding, supported integrations, troubleshooting, known limitations | P7-T8 | Docs reviewed |
| P8-T10 | BOTH | Security and privacy review of actual data flows, subprocessors, retention commitments (before external customers) | P8-T4 | Review notes committed |
| P8-T11 | BOTH | Pilot gate review and demo environment sign-off | all P8 | Gate checklist complete |

**Precautions for Phase 8**
- [ ] Retention, deletion, and backup policy defined **before** any external customer (G12).
- [ ] No compliance claims (G13).
- [ ] Rotate all demo/test secrets before opening to external users.
- [ ] Pilot users informed of known limitations (partial telemetry, intermittent failures, "not reproduced" is not "absent").

**Pilot Gate (all must be checked)**
- [ ] All guardrails G1–G14 verified
- [ ] Tenant isolation, redaction, allowlist, replay-restriction tests green
- [ ] Restore test performed
- [ ] Evaluation metrics measured and reported by scenario type
- [ ] Health, monitoring, alerting live
- [ ] Documentation and known-limitations page published
- [ ] Both engineers sign off

---

## 7. Investigation Logic Reference

### 7.1 Incident statuses

| Status | Meaning |
|---|---|
| `detected` | Rule or detector found a potential issue |
| `triaging` | Grouping signals, defining time window |
| `investigating` | Retrieving evidence, evaluating hypotheses |
| `reproduction_attempted` | One or more safe reproductions executed |
| `verified_in_test` | Controlled test supports the causal explanation under tested conditions |
| `strongly_supported` | Compelling evidence, verification incomplete |
| `inconclusive` | Insufficient evidence or competing explanations |
| `not_reproduced` | Attempt did not recreate the issue (does not prove absence) |
| `closed_reviewed` | A human reviewed or closed it |

### 7.2 Reproduction methods

| Method | Best for |
|---|---|
| API replay (sanitized, allowlisted, staging) | Backend/API errors |
| Automated test in isolated environment | Deterministic functional failures |
| Browser automation (Playwright, approved URL) | Frontend/user-journey failures |
| Controlled experiment (one condition at a time) | Testing a suspected cause |

### 7.3 LLM responsibilities and limits

**Does:** summarize selected evidence, propose candidate explanations, propose safe steps from a fixed tool catalogue, return machine-readable hypotheses with evidence IDs.
**Never:** invent logs/traces/code behavior/test results, label a cause verified on its own, bypass permissions, run arbitrary commands.

---

## 8. Testing and Evaluation

### 8.1 Test layers

| Layer | Examples |
|---|---|
| Unit | Parsing, normalization, grouping, scoring, permission policies |
| Contract | NestJS to Python APIs, shared event schemas |
| Integration | Ingestion, queue, persistence, incident lifecycle |
| Tenant isolation | Org A cannot read Org B data |
| Security | Redaction, credential scope, URL allowlists, replay restrictions |
| End to end | Demo app with injected faults |
| Regression | Detection/diagnosis quality does not drop |

### 8.2 Initial targets (provisional, on a labelled test set; measure a baseline first)

| Metric | Target | Measured (fill in) |
|---|---|---|
| Detection precision | ≥ 90% | |
| Detection recall | ≥ 85% | |
| Root-cause top-3 accuracy | ≥ 80% | |
| False-positive rate | ≤ 10% | |
| Reproduction success (known reproducible cases) | ≥ 70% | |
| Evidence traceability of key claims | 100% | |

Report results **per scenario type** (simple HTTP errors vs distributed/intermittent failures), not just overall.

---

## 9. Risk Register

| Risk | Mitigation | Owner |
|---|---|---|
| Incomplete telemetry gives wrong diagnosis | Show missing evidence; avoid asserting verified cause | E2 |
| False positives cause alert fatigue | Dedupe, per-service baselines, negative test cases | E2 |
| LLM hallucination | Evidence IDs, structured output, validators, human review | E2 |
| Unsafe request replay | Allowlist, sanitize, staging only, safe methods | E2 |
| Sensitive data exposure | Redaction, minimization, encryption, tenant isolation | E1 |
| Experiment escapes isolation | Dedicated workers, egress limits, resource limits, cleanup checks | E2 |
| Prompt injection via logs | Treat evidence as data; validate outputs; no tool access beyond catalogue | E2 |
| Two engineers spread thin | Keep MVP narrow; defer billing, agents, broad browser automation | BOTH |
| High infra/LLM cost | Async, quotas, sampling, small evidence bundles | BOTH |

**Stop-and-review triggers:** a tenant isolation test fails; a secret appears in a log or prompt; a replay hits a non-allowlisted target; any code path is found that writes to a customer repo. Stop feature work until fixed.

---

## 10. Post-MVP Roadmap (do not build now)

- Richer OpenTelemetry collector integrations and framework guides
- Deeper distributed trace and dependency analysis
- Read-only GitHub App with commit/deployment context
- Playwright reproduction for approved staging apps
- Semantic search over code/incidents (only when needed)
- Advanced causal inference and experiment selection
- Collaboration, notifications, issue-tracker integrations
- Billing after pilot validation; enterprise controls only after repeatable value

**Commercial validation:** onboard a small number of design-partner startups. Watch whether they connect telemetry without heavy help, whether incidents matter to them, whether reports save time, and whether they trust the security model.

---

## 11. Progress Tracker (update after every task)

Status values: `todo`, `in_progress`, `blocked`, `done`.

| Phase | Task | Owner | Status | PR / Notes |
|---|---|---|---|---|
| P1 | P1-T1 … P1-T12 | | todo | |
| P2 | P2-T1 … P2-T9 | | todo | |
| P3 | P3-T1 … P3-T8 | | todo | |
| P4 | P4-T1 … P4-T8 | | todo | |
| P5 | P5-T1 … P5-T7 | | todo | |
| P6 | P6-T1 … P6-T8 | | todo | |
| P7 | P7-T1 … P7-T9 | | todo | |
| P8 | P8-T1 … P8-T11 | | todo | |

**Current position:** `P1-T1` (not started)
**Last gate passed:** none

---

## Appendix A: Normalized Event Contract (minimum fields)

```json
{
  "event_id": "string (unique, for deduplication)",
  "organization_id": "assigned/validated by backend, not trusted from payload",
  "application_id": "string",
  "environment": "production | staging | test",
  "service_name": "string",
  "timestamp": "ISO-8601 UTC",
  "event_type": "log | metric | trace",
  "severity": "debug | info | warn | error | fatal (when applicable)",
  "message": "string, or metric name and value",
  "trace_id": "optional",
  "request_id": "optional",
  "attributes": { "redacted": "key-value pairs" }
}
```

## Appendix B: Hypothesis Record

```json
{
  "hypothesis_id": "string",
  "incident_id": "string",
  "statement": "string",
  "suspected_component": "string",
  "supporting_evidence_ids": ["..."],
  "contradicting_evidence_ids": ["..."],
  "confidence": "score or band, with explanation of features",
  "tests_proposed": ["..."],
  "tests_executed": ["..."],
  "result": "string",
  "status": "plausible | strongly_supported | verified_in_test | inconclusive | not_reproduced",
  "explanation": "string"
}
```

## Appendix C: Endpoint Map (illustrative; finalize in OpenAPI)

| Endpoint | Owner | Purpose |
|---|---|---|
| `POST /api/v1/events` | E1 | Ingest event batches |
| `POST /api/v1/applications` | E1 | Register application |
| `GET /api/v1/incidents` | E1 | List tenant incidents |
| `GET /api/v1/incidents/{id}` | E1 | Incident detail and evidence summary |
| `GET /api/v1/investigations/{id}` | E1 | Timeline, hypotheses, experiments |
| `GET /api/v1/reports/{id}` | E1 | Final diagnosis report |
| `POST /internal/v1/analyze` | E2 | Parse, aggregate, detect anomalies |
| `POST /internal/v1/investigations` | E2 | Start/continue investigation |
| `POST /internal/v1/reproductions` | E2 | Request approved reproduction |

## Appendix D: Data Model Checklist

`users`, `organizations`, `memberships`, `applications`, `integrations`, `services`, `events/logs`, `metrics`, `incidents`, `investigations`, `hypotheses`, `experiments`, `reports`, `audit_logs`. Every table carries a tenant identifier and is accessed only through tenant-authorized queries.

## Appendix E: Demo Scenario (acceptance test for the whole MVP)

1. Run the sample app (API + database dependency) in a test environment.
2. Inject a known fault (for example a test-only DB timeout or deliberately slow dependency).
3. Send telemetry to Aletheia AI.
4. Expect: incident detected, evidence correlated, multiple hypotheses formed, safe request attempted against test environment, results compared.
5. Expect the report to **correctly identify the injected fault, or clearly state that evidence is insufficient.** Anything else is a failed scenario.
