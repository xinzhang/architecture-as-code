# 08 — Reference Implementation

> **Owner:** Tech Lead (joint with AI Architect for PoC) · **Last updated:** YYYY-MM-DD

Working PoC / reference implementation that proves the architecture in `01`–`07`. Pair it with your team's companion engineering standards.

| Folder | Purpose | Standard |
|---|---|---|
| [`src/`](src/) | Agent, API and tool code (Python, uv workspace packages) | Team Python / monorepo standard |
| [`tests/`](tests/) | Unit, integration and AI evaluation tests (pytest) | Team testing & eval standard |
| [`infra/`](infra/) | AWS CDK stacks + GitHub Actions CI/CD | Team IaC & CI/CD standard |

## Rules

- Implement decisions recorded in [`../03-decisions/`](../03-decisions/); if code contradicts an ADR, raise a new ADR.
- Evaluation tests must use the thresholds in [`../04-ai-design/evaluation-strategy.md`](../04-ai-design/evaluation-strategy.md).
- When the PoC graduates, move code to the application repo and keep this as a reference.
