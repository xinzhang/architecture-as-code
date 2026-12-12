# C4 Level 1 — System Context

> **Owner:** AI Architect · **Reviewer:** Tech Lead · **Status:** Draft · **Last updated:** YYYY-MM-DD

Shows the AI system as one box, with the people and external systems it interacts with.

```mermaid
flowchart TB
    user["Employee / Customer<br/>(Person)"]
    admin["Ops / Admin<br/>(Person)"]
    ai["AI Assistant<br/>(Software System)"]
    idp["Identity Provider<br/>(Entra ID / Cognito)"]
    bedrock["Amazon Bedrock<br/>(LLM Provider)"]
    biz["Business Systems<br/>(CRM / ERP / APIs)"]
    docs["Document Sources<br/>(SharePoint / S3)"]

    user -->|Asks questions, runs tasks| ai
    admin -->|Monitors, configures| ai
    ai -->|Authenticates users| idp
    ai -->|Invokes models| bedrock
    ai -->|Calls tools via API / MCP| biz
    ai -->|Ingests content| docs
```

## Notes

- Replace placeholder actors and systems with real ones.
- Note trust boundaries and data classification on each external interaction.
