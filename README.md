# Architecture-as-Code Template Repository — Enterprise AWS AI Projects

> A version-controlled template for the architecture work behind an enterprise Generative AI or Agentic AI solution on AWS.
> Maintained by **Xin Zhang**, AI Solution Architect.

This repository is the **single source of truth (SSOT)** for a project's architecture: requirements, design, decisions, AI design, security, cost and delivery readiness. Everything is Markdown and Mermaid, reviewed through pull requests and kept alongside the application code. AI coding agents can read it directly as context.

**Contents**

1. [Project Lifecycle — The 7 Phases (Chronological Flow)](#1-project-lifecycle--the-7-phases-chronological-flow)
2. [How the 7 Phases Transform into This 8-Folder Repository](#2-how-the-7-phases-transform-into-this-8-folder-repository)
3. [The 10 Core Hands-on AI Solution Architect Deliverables](#3-the-10-core-hands-on-ai-solution-architect-deliverables)
4. [Architect vs. Tech Lead Ownership Summary](#4-architect-vs-tech-lead-ownership-summary)
5. [How to Use This Repository](#5-how-to-use-this-repository)

---

## 1. Project Lifecycle — The 7 Phases (Chronological Flow)

This is the **chronological workflow**: the order in which work happens across the project team (BA, AI Architect, Tech Lead, Security and Operations). Each phase ends with an output that feeds the next one.

```mermaid
flowchart LR
    P1["01 Discovery &<br/>Assessment"] --> P2["02 Solution<br/>Architecture"]
    P2 --> P3["03 Detailed<br/>Design"]
    P3 --> P4["04 Security &<br/>Governance"]
    P4 --> P5["05 Implementation"]
    P5 --> P6["06 Validation &<br/>Approval"]
    P6 --> P7["07 Production &<br/>Handover"]
```

| # | Phase | Focus | Key outputs |
|---|---|---|---|
| 01 | **Discovery & Assessment** | Understand the business problem and whether AI is the right fit | Business requirements, use-case catalogue, NFRs, current-state assessment |
| 02 | **Solution Architecture** | Shape the end-to-end solution and choose the technology | HLD, C4 diagrams, AWS service selection, ADRs, deployment architecture |
| 03 | **Detailed Design** | Specify how the AI parts work | Agent & orchestration design, RAG design, memory design, API/tool contracts, LLD |
| 04 | **Security & Governance** | Make the solution safe and compliant | Threat model, IAM design, AI guardrails, compliance mapping |
| 05 | **Implementation** | Prove and build the solution | PoC / reference implementation, IaC, engineering backlog |
| 06 | **Validation & Approval** | Show it meets quality, performance and cost targets | AI evaluation results, performance tests, cost analysis, ARB approval |
| 07 | **Production & Handover** | Go live and hand over to operations | Production readiness checklist, runbooks, monitoring, roadmap for next phases |

---

## 2. How the 7 Phases Transform into This 8-Folder Repository

The same body of work can be viewed through **three lenses**. They are not competing structures; each one answers a different question.

| Lens | Count | Answers the question | Organised by |
|---|---|---|---|
| **Phases** | 7 | *When* does the work happen, and who is involved? | Time (chronological, whole team: BA, Architect, Tech Lead, Security, Ops) |
| **Core deliverables** | 10 | *What* must the Hands-on AI Solution Architect personally own? | Accountability (the distilled subset owned by the architect) |
| **Folders** | 8 | *Where* does each artifact live and get maintained? | Topic (single source of truth in Git) |

**7 → 10 → 8 in short:** the 7 phases produce many artifacts across the whole team. From those, **10 core deliverables** are the ones the architect owns personally. This repository stores them, plus the supporting inputs and outputs, in **8 topic folders**. Each folder is a long-lived document that keeps evolving, not a phase that closes once and is done.

### Why 8 folders instead of 7?

A Git repository is organised by **topic**, not by **time**, because documents keep changing after their phase ends:

- **Split out of Phase 02 (Solution Architecture):**
  - **ADRs → [`03-decisions/`](03-decisions/)**: decisions are made throughout the project, are immutable once accepted (superseded, never edited) and are reviewed one at a time.
  - **Cost & capacity → [`06-cost/`](06-cost/)**: estimates are re-baselined whenever usage, models or pricing change. Finance and platform teams review them on their own.
- **Phase 03 (Detailed Design)** becomes **[`04-ai-design/`](04-ai-design/)**, which focuses on the AI-specific design that sets an AI architect apart. Conventional LLD and API contracts live in application repos and are owned by the Tech Lead.
- **Phases 05, 06 and 07 consolidate:**
  - **[`07-delivery/`](07-delivery/)** holds the roadmap, risks and the production-readiness gate (validation, approval, handover).
  - **[`08-reference-implementation/`](08-reference-implementation/)** holds the PoC code, tests and IaC from Implementation.
  - AI evaluation thresholds (Phase 06) are defined in [`04-ai-design/evaluation-strategy.md`](04-ai-design/evaluation-strategy.md) and checked in the readiness gate.

### Mapping diagram

```mermaid
flowchart LR
    subgraph PH["7 Phases (chronological)"]
        direction TB
        P1["01 Discovery & Assessment"]
        P2["02 Solution Architecture"]
        P3["03 Detailed Design"]
        P4["04 Security & Governance"]
        P5["05 Implementation"]
        P6["06 Validation & Approval"]
        P7["07 Production & Handover"]
    end

    subgraph FD["8 Folders (topic-based SSOT)"]
        direction TB
        F1["01-discovery/"]
        F2["02-architecture/"]
        F3["03-decisions/"]
        F4["04-ai-design/"]
        F5["05-security/"]
        F6["06-cost/"]
        F7["07-delivery/"]
        F8["08-reference-implementation/"]
    end

    P1 --> F1
    P2 --> F2
    P2 -->|ADRs split out| F3
    P2 -->|cost split out| F6
    P3 --> F4
    P4 --> F5
    P5 --> F8
    P5 -->|backlog / roadmap| F7
    P6 -->|eval thresholds| F4
    P6 -->|cost validation| F6
    P6 -->|approval gate| F7
    P7 --> F7
```

### Phase-to-folder mapping table

| Phase | Folder(s) | Template files |
|---|---|---|
| 01 Discovery & Assessment | [`01-discovery/`](01-discovery/) | [business-requirements.md](01-discovery/business-requirements.md) · [use-cases.md](01-discovery/use-cases.md) · [non-functional-requirements.md](01-discovery/non-functional-requirements.md) |
| 02 Solution Architecture | [`02-architecture/`](02-architecture/) | [high-level-design.md](02-architecture/high-level-design.md) · [c4-context.md](02-architecture/c4-context.md) · [c4-container.md](02-architecture/c4-container.md) · [deployment-architecture.md](02-architecture/deployment-architecture.md) |
| 02 Solution Architecture *(decisions, split out)* | [`03-decisions/`](03-decisions/) | [ADR-000-template.md](03-decisions/ADR-000-template.md) · [ADR-001-agent-framework.md](03-decisions/ADR-001-agent-framework.md) · [ADR-002-runtime-selection.md](03-decisions/ADR-002-runtime-selection.md) · [ADR-003-vector-database.md](03-decisions/ADR-003-vector-database.md) |
| 03 Detailed Design | [`04-ai-design/`](04-ai-design/) | [agent-orchestration.md](04-ai-design/agent-orchestration.md) · [rag-design.md](04-ai-design/rag-design.md) · [memory-strategy.md](04-ai-design/memory-strategy.md) · [evaluation-strategy.md](04-ai-design/evaluation-strategy.md) |
| 04 Security & Governance | [`05-security/`](05-security/) | [threat-model.md](05-security/threat-model.md) · [iam-design.md](05-security/iam-design.md) · [ai-guardrails.md](05-security/ai-guardrails.md) |
| 02 + 06 *(cost, split out)* | [`06-cost/`](06-cost/) | [cost-estimation.md](06-cost/cost-estimation.md) · [capacity-planning.md](06-cost/capacity-planning.md) |
| 05 Implementation *(planning)* · 06 Validation & Approval · 07 Production & Handover | [`07-delivery/`](07-delivery/) | [technical-roadmap.md](07-delivery/technical-roadmap.md) · [architecture-risks.md](07-delivery/architecture-risks.md) · [production-readiness.md](07-delivery/production-readiness.md) |
| 05 Implementation *(code)* | [`08-reference-implementation/`](08-reference-implementation/) | [README.md](08-reference-implementation/README.md) · [src/](08-reference-implementation/src/) · [tests/](08-reference-implementation/tests/) · [infra/](08-reference-implementation/infra/) |

---

## 3. The 10 Core Hands-on AI Solution Architect Deliverables

These are the deliverables a **Hands-on AI Solution Architect** should personally own on every substantial AI project. Each one maps to a specific place in this repository.

| # | Deliverable | Folder | File(s) |
|---|---|---|---|
| 1 | Solution Architecture Document (SAD / HLD) | [`02-architecture/`](02-architecture/) | [high-level-design.md](02-architecture/high-level-design.md) · [deployment-architecture.md](02-architecture/deployment-architecture.md) |
| 2 | C4 architecture diagrams | [`02-architecture/`](02-architecture/) | [c4-context.md](02-architecture/c4-context.md) · [c4-container.md](02-architecture/c4-container.md) |
| 3 | Architecture Decision Records (ADRs) | [`03-decisions/`](03-decisions/) | [ADR-000-template.md](03-decisions/ADR-000-template.md) and ADR-001…003 |
| 4 | AI Agent and Orchestration Design | [`04-ai-design/`](04-ai-design/) | [agent-orchestration.md](04-ai-design/agent-orchestration.md) · [memory-strategy.md](04-ai-design/memory-strategy.md) |
| 5 | Data and RAG Architecture | [`04-ai-design/`](04-ai-design/) | [rag-design.md](04-ai-design/rag-design.md) |
| 6 | Security and AI Governance Design | [`05-security/`](05-security/) | [threat-model.md](05-security/threat-model.md) · [iam-design.md](05-security/iam-design.md) · [ai-guardrails.md](05-security/ai-guardrails.md) |
| 7 | AWS Cost and Capacity Estimation | [`06-cost/`](06-cost/) | [cost-estimation.md](06-cost/cost-estimation.md) · [capacity-planning.md](06-cost/capacity-planning.md) |
| 8 | AI Evaluation and Acceptance Strategy | [`04-ai-design/`](04-ai-design/) | [evaluation-strategy.md](04-ai-design/evaluation-strategy.md) |
| 9 | Working PoC / Reference Implementation | [`08-reference-implementation/`](08-reference-implementation/) | [README.md](08-reference-implementation/README.md) · `src/` · `tests/` · `infra/` |
| 10 | Technical Delivery Roadmap | [`07-delivery/`](07-delivery/) | [technical-roadmap.md](07-delivery/technical-roadmap.md) · [architecture-risks.md](07-delivery/architecture-risks.md) |

The remaining files ([`01-discovery/`](01-discovery/) and [production-readiness.md](07-delivery/production-readiness.md)) are **supporting inputs and gates**. The architect contributes to them and reviews them, but they are owned jointly with the BA/Product Owner and the Tech Lead/Operations.

---

## 4. Architect vs. Tech Lead Ownership Summary

The architect owns **designing the right solution**. The Tech Lead owns **building the solution correctly**. Use this table to decide who maintains and approves each file.

| File / area | AI Architect | Tech Lead | Others |
|---|---|---|---|
| `01-discovery/` business requirements, use cases | Reviewer | Contributor | **Owner:** BA / Product Owner |
| `01-discovery/non-functional-requirements.md` | Owner | Reviewer | Security (contributor) |
| `02-architecture/` HLD, C4, deployment | Owner | Reviewer | Platform Tech Lead (contributor) |
| `03-decisions/` ADRs | Owner | Contributor | — |
| `04-ai-design/` orchestration, RAG, memory | Owner | Contributor | AI Engineers (contributor) |
| `04-ai-design/evaluation-strategy.md` | Owner / Joint | Contributor | Product Owner (acceptance) |
| `05-security/` threat model, IAM, guardrails | Owner / Joint | Contributor | Security (reviewer / approver) |
| `06-cost/` cost & capacity | Owner | Contributor | Finance / Platform (reviewer) |
| `07-delivery/technical-roadmap.md`, `architecture-risks.md` | Owner | Contributor | Product Owner (reviewer) |
| `07-delivery/production-readiness.md` | Reviewer | Owner | Operations (joint) |
| `08-reference-implementation/` PoC code & tests | Joint | Joint | — |
| `08-reference-implementation/infra/` IaC & CI/CD | Reviewer | Owner | Platform team |
| LLD, API specs, DB schemas *(application repos)* | Reviewer | Owner | — |

*Owner* = writes and maintains · *Reviewer* = must approve PRs · *Contributor* = provides input · *Joint* = shared ownership. Adjust to your organisation.

---

## 5. How to Use This Repository

### Start a new AI project

```bash
git clone <this-template-repo-url> my-ai-project-architecture
cd my-ai-project-architecture
rm -rf .git && git init -b main      # start clean history for the new project
```

1. Fill in [`01-discovery/`](01-discovery/) with the BA/Product Owner first.
2. Draft the [HLD](02-architecture/high-level-design.md) and [C4 diagrams](02-architecture/c4-context.md), then raise ADRs (copy [ADR-000-template.md](03-decisions/ADR-000-template.md)).
3. Complete [`04-ai-design/`](04-ai-design/), [`05-security/`](05-security/) and [`06-cost/`](06-cost/) before the Architecture Review Board (ARB).
4. Build the PoC in [`08-reference-implementation/`](08-reference-implementation/) and track go-live in [`07-delivery/`](07-delivery/).
5. Replace every `YYYY-MM-DD`, `TODO` and placeholder. Delete sections that genuinely don't apply.

### Work through pull requests

- One document or decision per PR where practical. The **owner** in Section 4 writes it and the **reviewer** approves it.
- ADRs are never deleted. Mark them `Superseded by ADR-NNN` and add a new ADR.
- Keep Mermaid diagrams valid and cost estimates dated (region, pricing source, date).

### Let AI coding agents use it

AI coding agents (Claude Code, Codex, Cursor and others) should read [`AGENTS.md`](AGENTS.md) first, then use the whole repository as context. ADRs and design docs tell them *what* to build and *why*, so the code they generate stays aligned with the agreed architecture.

### Companion engineering standards

This repository covers the **architecture** (*what* and *why*). Pair it with your team's **engineering standards / project blueprint** (*how*) for [`08-reference-implementation/`](08-reference-implementation/):

- **Application & monorepo layout**: Python project structure, linting, tests, and container builds for `src/` and `tests/`.
- **IaC & CI/CD**: AWS CDK / Terraform stacks, compliance checks, and deployment pipelines for `infra/`.

---

<sub>Template based on enterprise AWS AI architecture practice (AWS Well-Architected, Agentic AI Lens, ADR guidance). Adapt freely.</sub>
