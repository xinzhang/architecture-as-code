# C4 Level 2 — Containers

> **Owner:** AI Architect · **Reviewer:** Tech Lead · **Status:** Draft · **Last updated:** YYYY-MM-DD

Breaks the AI system into deployable containers and shows how they communicate.

```mermaid
flowchart TB
    ui["Web UI<br/>React / Next.js"]
    api["API Gateway + Auth"]
    orch["Agent Orchestrator<br/>AgentCore Runtime / ECS / EKS"]
    llm["Amazon Bedrock<br/>Foundation Models"]
    kb["Knowledge Base<br/>Vector Store (RAG)"]
    tools["Business Tools<br/>API / MCP"]
    mem["Session & Memory Store"]
    obs["Observability<br/>CloudWatch / X-Ray"]

    ui -->|HTTPS / SSE| api
    api --> orch
    orch --> llm
    orch --> kb
    orch --> tools
    orch --> mem
    orch -.->|traces, metrics| obs
```

## Notes

- Record technology choices against the matching ADR in [03-decisions](../03-decisions/).
- Mark sync vs async calls and any queues or event buses.
