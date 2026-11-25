# Architecture Patterns & Runtime Views (`architecture/patterns/`)

Implementation-level deployment topologies and runtime sequence diagrams that sit beneath the high-level TOGAF BDAT views in [architecture/](../).

| Pattern | Scope | Editable Mermaid Source |
|---|---|---|
| [Know → Decide → Reason (Deterministic-First Hybrid AI)](know-decide-reason-pattern.md) | Three-tier computation model (Deterministic Software → Decision 1.1 pre/post-generation switchboard → MAF Generative Agent), four-layer form-scaling ladder, dual-knowledge skill packages, and traceable provenance. | *(embedded Mermaid)* |
| [ACA Plan B + MAF 1.0 ALZ Deployment](aca-maf-plan-b-deployment.md) | Concrete BC Gov Azure Landing Zone deployment of MAF 1.0 containers on private ACA + Private Endpoints + Shared AI Services Hub APIM (`WP-01B` / `WP-02`). | [aca-maf-plan-b-alz-deployment.mmd](../../diagrams/aca-maf-plan-b-alz-deployment.mmd) |
| [MAF 1.0 V2 Specialist Workflow Sequence](maf-specialist-workflow-sequence.md) | End-to-end runtime turn sequence inside a MAF 1.0 specialist (`hosts/` → `TurnGateExecutor` → `StepValidatorExecutor` → `ClarifyAgentExecutor` → `SkillsProvider` → Hub `/chat/completions` + deterministic PDF boundary + scripted fallback). | [maf-specialist-workflow-sequence.mmd](../../diagrams/maf-specialist-workflow-sequence.mmd) |
| [Shared Orchestrator and Headless Capabilities](shared-orchestrator-headless-capabilities.md) | When to co-host multiple bounded capabilities and when to deploy domain/specialist agents separately, while preserving A2A/MCP boundaries and federated ownership. | *(embedded Mermaid)* |
| [Choosing Agent Orchestration Patterns](choosing-agent-orchestration-patterns.md) | When to use one agent, sequential, handoff, concurrent, group-chat, or dynamic-planning orchestration, with BC Government controls and decision criteria. | *(embedded text flow)* |
