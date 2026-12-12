# AGENTS.md — Rules for AI Coding Agents

This repository is the **architecture Single Source of Truth** for an enterprise AWS AI project.
Read it as context before implementing features in application repositories.

## Layout

| Folder | Contains |
|---|---|
| `01-discovery/` | Business requirements, use cases, NFRs |
| `02-architecture/` | HLD, C4 context/container, deployment architecture |
| `03-decisions/` | Architecture Decision Records (ADRs) |
| `04-ai-design/` | Agent orchestration, RAG, memory, evaluation |
| `05-security/` | Threat model, IAM, AI guardrails |
| `06-cost/` | Cost estimation, capacity planning |
| `07-delivery/` | Roadmap, risks, production readiness |
| `08-reference-implementation/` | PoC code (`src/`), tests, IaC (`infra/`) |

## Rules

1. **Never delete or rewrite an accepted ADR.** Create a new ADR and mark the old one `Superseded by ADR-NNN`.
2. **Keep Mermaid diagrams valid.** Re-render (e.g. `npx @mermaid-js/mermaid-cli`) after editing.
3. **Keep cost estimates dated.** Every figure needs a "Last updated" date, region and pricing source.
4. **Keep links relative** and working; update `README.md` when adding or renaming files.
5. **Do not invent decisions.** If a section is unknown, leave a `TODO:` with an owner, not a guess.
6. **No secrets, customer data or PII** in this repo — reference secret names, not values.
7. Code changes under `08-reference-implementation/` follow your team's engineering standards (monorepo layout, IaC, and CI/CD).
8. Prefer small PRs; one document or decision per PR where practical.
