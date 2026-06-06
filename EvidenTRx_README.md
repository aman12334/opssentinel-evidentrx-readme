# EvidentRx — 340B Compliance Audit & Investigation Platform

Enterprise-grade 340B pharmaceutical compliance platform built for covered entities, contract pharmacies, and compliance teams. Detects violations, investigates patterns, and generates audit-ready documentation.

---

## What is 340B?

The 340B Drug Pricing Program requires pharmaceutical manufacturers to provide outpatient drugs to eligible health care organizations at significantly reduced prices. Violations — duplicate discounts, Medicaid overlap, contract pharmacy eligibility breaches — carry serious regulatory and financial consequences.

---

## Platform Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                           EvidentRx                                  │
├──────────────────────────────────────────────────────────────────────┤
│  Phase 1 │ PostgreSQL Schema      (ref / ops / audit / meta)         │
│  Phase 2 │ Synthetic Simulation   (event-driven 340B transaction data)│
│  Phase 3 │ Deterministic Rules    (10 compliance rules, keyset paged) │
│  Phase 4 │ Case Orchestration     (clustering, lifecycle, evidence)   │
│  Phase 5 │ Agentic Runtime        (LangGraph multi-agent workflow)    │
├──────────────────────────────────────────────────────────────────────┤
│  API      │ FastAPI + async SQLAlchemy  (port 8000)                   │
│  Dashboard│ Next.js 14 + Tailwind       (port 3000)                   │
│  Tasks    │ Celery + Redis              (background workers)          │
│  Infra    │ Helm chart, NetworkPolicy, PodDisruptionBudget            │
└──────────────────────────────────────────────────────────────────────┘
```

**Core principle:** The deterministic rules engine is the single source of truth for compliance violations. LLMs are used only for analysis, summarization, and audit narrative — never for violation determination.

---

## System Design

### End-to-End Data Flow

```
External Data Sources
  ├── HRSA 340B OPAIS (covered entities, contract pharmacies)
  ├── CMS Medicaid exclusion file
  ├── NPPES provider registry
  └── FDA NDC drug directory
          │
          ▼
  ┌──────────────────┐
  │  Ingestion Layer │  loaders + SCD2 upsert → ref schema
  └──────────────────┘
          │
          ▼
  ┌──────────────────┐
  │   Simulation     │  Purchase → Inventory (FIFO) → Dispense
  │   (dev / test)   │  → Claim → SplitBilling  (+violation injection)
  └──────────────────┘
          │
          ▼  ops schema (range-partitioned)
  ┌──────────────────────────┐
  │  Deterministic Rules     │  10 SQL-based rules, keyset-paginated
  │  Engine                  │  → immutable audit_findings snapshots
  └──────────────────────────┘
          │
          ▼  audit schema
  ┌──────────────────────────┐
  │  Investigation &         │  finding clustering → InvestigationCase
  │  Case Orchestration      │  lifecycle state machine
  │                          │  evidence aggregation + timeline
  └──────────────────────────┘
          │
          ▼
  ┌──────────────────────────┐
  │  Agentic Runtime         │  LangGraph workflow (8 nodes)
  │  (Phase 5)               │  reasoning traces → audit.reasoning_traces
  └──────────────────────────┘
          │
          ▼
  ┌──────────────────────────┐
  │  FastAPI + Next.js       │  REST API + React dashboard
  │  Dashboard               │  cases / findings / graph / reports
  └──────────────────────────┘
```

### LangGraph Agent Workflow

```
case_intake
    │
    ▼
classification              ← fast label (violation category + severity)
    │
    ▼
evidence_aggregation        ← pattern detection across findings + claims
    │
    ▼
risk_prioritization         ← financial exposure scoring, escalation rank
    │
    ▼
pattern_analysis            ← deep reasoning, temporal anomaly correlation
    │
    ▼ [conditional: needs_deep_analysis?]
    ├── YES ──► deep_analysis      ← adversarial review (stress-test narrative)
    │               │
    └── NO ─────────┤
                    ▼
         narrative_generation     ← HRSA audit-ready prose, executive summary
                    │
                    ▼
         escalation_decision      ← pure logic (no LLM)
                    │
         [conditional: escalation_route]
         ├── hitl          ──► human_review     (Critical — HITL gate)
         ├── analyst_queue ──► analyst_queue    (High — senior analyst)
         └── auto          ──► case_summary     (Medium/Low — automated)
                                     │
                                    END
```

**Agents and their roles:**

| Agent | Responsibility | Model |
|---|---|---|
| `InvestigationOrchestratorAgent` | Coordinates workflow, no LLM calls | — |
| `ClassificationAgent` | Labels violation category and severity | fast model |
| `EvidenceAnalysisAgent` | Pattern detection, temporal anomaly correlation | mid model |
| `RiskPrioritizationAgent` | Exposure scoring, escalation recommendations | mid model |
| `DeepAnalysisAgent` | Adversarial review of borderline cases | large model |
| `ComplianceNarrativeAgent` | HRSA audit prose, executive summaries | large model |

Every agent execution writes:
- Immutable reasoning trace → `audit.reasoning_traces`
- Agent run record → `audit.agent_runs`
- Resumable workflow checkpoint → `audit.workflow_checkpoints`

### Investigation Case Lifecycle

```
OPEN → TRIAGED → INVESTIGATING → ESCALATED → RESOLVED
                             ↘              ↗
                          FALSE_POSITIVE
```

### Background Task Workers (Celery)

| Task | Purpose |
|---|---|
| `SplitBillingValidator` | Validates accumulator balances asynchronously |
| `DisputeProcessor` | Handles manufacturer dispute workflows |
| `PriorAuthProcessor` | Prior authorization adjudication |
| `DrugInteractionScanner` | NDC-level drug interaction screening |
| `RiskAggregation` | Rolls up entity-level risk scores |
| `SLAMonitor` | Tracks investigation SLA compliance |
| `ReportBuilder` | Async PDF/DOCX/HTML report generation |
| `PrescriberMonitor` | Flags prescriber-level anomaly patterns |

---

## Phase 1 — PostgreSQL Schema

Four schema namespaces:

| Namespace | Purpose |
|---|---|
| `ref` | Reference data — covered entities, contract pharmacies, NDC drugs, providers (SCD2) |
| `ops` | Operational transactions — purchases, dispenses, claims, split billing (partitioned) |
| `audit` | Compliance findings, investigation cases, reasoning traces |
| `meta` | Ingestion batch tracking, alembic version |

- SCD Type 2 for all reference tables
- Range-partitioned operational tables (composite PKs)
- Immutable evidence snapshots on `audit.audit_findings`
- Append-only `audit.reasoning_traces` for AI reasoning lineage

---

## Phase 2 — Synthetic Operational Simulation

Event-driven healthcare workflow simulation for generating realistic 340B transaction data.

**Causal chain:**
```
Purchase → InventoryPool (FIFO) → Dispense → Claim → SplitBilling
```

**Violation types injected at generation time:**
- Duplicate discount (340B purchase + Medicaid billing)
- Contract pharmacy eligibility (unregistered pharmacy)
- Split billing mismatch (negative accumulator balance)
- Temporal mismatch (dispense before CE program start)

```bash
python run_simulation.py --ces 50 --weeks 52 --violation-rate 0.07 --seed 42
```

---

## Phase 3 — Deterministic Rules Engine

10 compliance rules evaluated against `ops.split_billing`:

| Rule | Category | Severity |
|---|---|---|
| DD-001 | Duplicate Discount — 340B + Medicaid, same patient | Critical |
| DD-002 | Duplicate Discount — 340B + Medicaid, no carve-out | High |
| MEO-001 | Carve-out elected but 340B dispensed to Medicaid | Critical |
| MEO-002 | Carve-in with Medicaid billing on non-340B purchase | High |
| CPE-001 | Dispensed at unregistered contract pharmacy | Critical |
| CPE-002 | Dispensed after contract pharmacy termination | High |
| SB-001 | Accumulator balance negative (over-dispensed) | High |
| EE-001 | Dispensed after CE terminated from 340B program | Critical |
| DQ-001 | Missing patient identifier on 340B dispense | Medium |
| DQ-002 | NDC not found in FDA drug directory | Low |

- Keyset-paginated batch processing (scales to millions of rows)
- Immutable evidence snapshots at detection time
- Dedup-safe reruns

```bash
python run_rules_engine.py
python run_rules_engine.py --batch-id <uuid>
```

---

## Phase 4 — Investigation & Case Orchestration

Groups related findings into investigation cases and manages their lifecycle.

**Clustering logic:**
- Groups by covered entity + violation type
- NDC-level sub-grouping for drug-specific violations
- 14-day temporal sweep window
- Result: 50 related findings → 1 investigation case

**Services:**
- `CaseBuilderService` — clusters findings into cases
- `InvestigationLifecycleService` — enforces state transitions
- `EvidenceAggregationService` — risk snapshots and financial exposure
- `TimelineService` — append-only audit event log

```bash
python run_investigation.py build
python run_investigation.py status <case_id>
python run_investigation.py history <case_id>
```

---

## Phase 5 — Agentic Investigation Runtime

LangGraph-based multi-agent workflow for AI-assisted case investigation.

**LLM provider abstraction:**
- Anthropic Claude (primary, with prompt caching)
- OpenAI GPT-4 (fallback)
- Per-node model routing based on task complexity

```bash
python run_agents.py run <case_id>
python run_agents.py run <case_id> --resume
python run_agents.py batch --limit 10
```

---

## Getting Started

### Prerequisites

Install these before running `make setup`:

| Requirement | Version | Install |
|---|---|---|
| Python | 3.11+ | `brew install python@3.11` |
| PostgreSQL | 14+ | `brew install postgresql@15` |
| Node.js | 18+ | `brew install node` |

> Redis is only required if you run background workers (`celery`). For basic local dev it is not needed.

### Quickstart

```bash
# 1. Clone the repo
git clone https://github.com/aman12334/EvidentRx.git
cd EvidentRx

# 2. Copy and configure environment variables
cp .env.example .env
# Open .env — the defaults work for local Postgres with no password.
# Set ANTHROPIC_API_KEY if you want to run Phase 5 AI agents.

# 3. First-time setup (creates .venv, installs deps, migrates DB, seeds demo data)
make setup

# 4. Start API + Dashboard
make start
#  → API:       http://localhost:8000
#  → Dashboard: http://localhost:3000
#  → API docs:  http://localhost:8000/docs
```

`make setup` only needs to be run once. After that, `make start` is all you need.

### Other make targets

```bash
make api        # API server only  (port 8000)
make ui         # Dashboard only   (port 3000)
make seed       # Re-seed demo investigation data
make migrate    # Run Alembic migrations
make rules      # Run deterministic compliance rules engine
make status     # Health check — DB counts + server status
make reset      # Wipe all data and re-seed (dev only)
make lint       # ruff + mypy
make test       # pytest unit tests
make clean      # Remove .venv, __pycache__, .next, node_modules
```

### Manual setup (without make)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
alembic upgrade head
python run_ingestion.py
python run_simulation.py --ces 50 --weeks 52
python run_rules_engine.py
python run_investigation.py build
uvicorn api.main:app --reload --port 8000
cd frontend && npm install && npm run dev
```

---

## Dashboard Pages

| Route | Description |
|---|---|
| `/dashboard` | Executive summary — open cases, critical findings, SLA status |
| `/investigations` | Investigation case list with status and risk filters |
| `/cases` | Individual case detail — evidence, timeline, agent traces |
| `/findings` | Raw compliance findings browser |
| `/entities` | Covered entity and contract pharmacy registry |
| `/providers` | Provider directory with anomaly flags |
| `/graph` | Entity relationship graph |
| `/analytics` | Trend analysis, violation breakdown, financial exposure |
| `/reports` | Generate and download PDF/DOCX audit reports |
| `/search` | Full-text search across cases, findings, entities |
| `/settings` | Platform configuration |

---

## Project Structure

```
EvidentRx/
├── api/                        # FastAPI application
│   ├── routers/                # REST endpoints (cases, findings, entities, ...)
│   └── main.py
├── app/                        # SQLAlchemy models + DB config
│   └── models/
│       ├── reference/          # CoveredEntity, ContractPharmacy, NdcDrug, Provider
│       ├── operational/        # Purchase, Dispense, Claim, SplitBilling
│       └── audit/              # ComplianceRule, AuditFinding, InvestigationCase, ...
├── agents/                     # LangGraph agentic runtime
│   ├── agents/                 # EvidenceAnalysis, RiskPrioritization, Narrative, Deep
│   ├── nodes/                  # LangGraph graph nodes (pure functions)
│   ├── llm/                    # Anthropic + OpenAI provider abstraction
│   ├── memory/                 # Workflow + case memory
│   ├── persistence/            # Reasoning traces + checkpoint manager
│   ├── graph.py                # Compiled LangGraph workflow
│   └── state.py                # InvestigationState TypedDict
├── auth/                       # JWT, RBAC, session, tenant isolation
├── database/
│   ├── schema/                 # Raw DDL (001-006)
│   ├── migrations/             # Alembic versions
│   └── seeds/                  # Compliance rules seed data
├── evaluation/                 # Agent eval harness, calibration, drift detection
├── frontend/                   # Next.js 14 dashboard
│   └── src/
│       ├── app/                # App Router pages
│       ├── components/         # React components
│       └── lib/                # API clients, hooks, stores, types
├── governance/                 # PHI handling, audit log, event store, retention
├── ingestion/                  # Data ingestion pipeline
│   ├── loaders/                # CE, Medicaid exclusion, NPPES, NDC loaders
│   └── normalizers.py          # NDC normalization, SCD2 upsert
├── investigation/              # Case orchestration
│   ├── domain/                 # State machine, clustering algorithm
│   └── services/               # CaseBuilder, Lifecycle, Evidence, Timeline
├── observability/              # OpenTelemetry tracing, metrics, LangGraph tracer
├── reporting/                  # PDF, DOCX, HTML, Markdown, JSON report generators
├── rules_engine/               # Deterministic compliance rules
│   └── rules/                  # dd_001, meo_001, cpe_001, sb_001, ee_001, dq_001, ...
├── saas/                       # Multi-tenant SaaS layer (billing, orgs, marketplace)
├── simulation/                 # Synthetic data generator
│   ├── generators/             # purchases, dispenses, claims, split_billing
│   ├── violations/             # Violation injectors
│   └── orchestrator.py
├── tasks/                      # Celery background workers
├── evidentrx.py                # Platform CLI (setup, start, seed, status, reset)
├── Makefile                    # Shortcut targets
├── run_simulation.py
├── run_rules_engine.py
├── run_investigation.py
├── run_agents.py
└── run_ingestion.py
```

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `JWT_SECRET_KEY` | ✅ | JWT signing key (≥ 32 chars) |
| `ANTHROPIC_API_KEY` | Phase 5 only | Claude API key |
| `OPENAI_API_KEY` | Optional | Fallback LLM provider |
| `REDIS_URL` | Workers only | Redis for Celery broker |
| `DATABASE_ECHO` | No | Log all SQL (default: false) |
| `LOG_LEVEL` | No | Logging level (default: INFO) |
| `OTLP_ENDPOINT` | No | OpenTelemetry collector endpoint |
| `AWS_ACCESS_KEY_ID` | No | S3 backup + Secrets Manager |

See [.env.example](.env.example) for all options with comments.

---

## License

Private — EvidentRx. All rights reserved.
