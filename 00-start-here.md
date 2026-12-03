# BC Government AI Front Door

> **Status:** Architecture workbench / starting point — not an approved target architecture.
>
> **Core hypothesis:** **Centralized governance, federated discovery, progressive disclosure.**

## Purpose

Develop and test a secure, scalable, federated AI-assisted service platform for BC Government: one discoverable front door for authoritative knowledge, specialist agents, deterministic APIs/workflows, guided form completion, MCP tools, and human service.

The citizen should be able to state a goal without knowing the responsible ministry, branch, website, form, or system. The front door should identify the right governed capability, progressively load only the context needed, delegate safely, and preserve human support for complex or high-risk cases.

## Architecture in one line

**Citizen (or Citizen's AI Agent) → BC.Gov Front Door → domain discovery → domain front door → SME capability discovery → instructions/skills → references → MCP tools/services → government systems or human service**

## Architectural principles

The authoritative principle set is in [Architecture principles](06-architecture-principles.md). In summary:

1. **AI-native by design: citizen and external-agent intent first; no wrong door.**
2. **Progressive disclosure is the core scalability mechanism** (`manifest → instructions/skills → references → scoped MCP tools`).
3. **Centralized governance; federated domain discovery and execution.**
4. **Separate discovery from authorization; enforce trust boundaries outside prompts.**
5. **Typed, minimal-context handoffs.**
6. **Make uncertainty explicit.**
7. **Humans remain part of the service system.**
8. **Keep architectural concerns separate.**
9. **Build incrementally and organically; scale by registration.**

## Current Microsoft implementation target (subject to architecture review)

| Concern | Target option | Architectural role |
|---|---|---|
| Public & agent experience | BC.Gov Web App (Azure Container Apps) + External A2A Ingress + Azure Front Door and optional regional Application Gateway WAF v2 | Approved Layer-7 ingress, DDoS/WAF defence in depth, and entry for human citizens and external AI agents (e.g., Grok, Muse, Duet, Autopilot) |
| Front-door runtime | **MAF 1.0 on Azure Container Apps (Plan B, proven in TEST ALZ)**; Foundry Hosted Agent is an optional later host (`WP-01A` gate) | Hybrid orchestration (rules + semantic shortlisting + LLM fallback) |
| Domain & specialist agents | **MAF 1.0 specialists on ACA today**; Foundry Hosted Agents for stateful specialists and Prompt Agents only once Hub/policy gates clear; delegation via A2A v1.0 | Governed specialist execution (Copilot Studio restricted to Zone 3 internal) |
| Runtime discovery | Git → asymmetrically signed Blob bundles → Azure AI Search | Compact Level-1 semantic shortlisting + signed revocation list (Cosmos DB added in Stage 2+) |
| Instructions & references | Azure Storage (Blob) + GitOps CI/CD | Versioned, asymmetrically signed `AGENT.md`, `SKILL.md`, and authoritative refs (Key Vault key) |
| Tool interoperability | Azure API Management (AI Gateway) over Streamable HTTP (`/mcp`) | Mandatory MCP/API gateway, JWT/Entra Agent ID validation, tool rate/quota & schema enforcement |
| Human escalation | Deep-link + citizen-carried summary (Zone 1); Azure Service Bus (Zone 2+) | Warm handoff without collecting unconsented Zone 1 PII |
| Agent inventory/governance | Microsoft Agent 365 | Out-of-band enterprise inventory, lifecycle, and risk control plane (deferred to Stage 2+) |
| Agent identity/access | Microsoft Entra Agent ID (1 Blueprint per trust boundary) + Entra External ID (BCSC OIDC) | Non-human agent identity; Zone 2 citizen delegation gated by ADR-015 / WP-05 (OBO unproven) |
| Security/compliance | Microsoft Defender for Cloud / XDR for AI, Purview, Azure Monitor (OpenTelemetry) | Threat detection, audit, DLP, and distributed tracing |

This target architecture is synthesized in [external/bc_gov_ai_front_door_architecture_research.md](research/external/bc_gov_ai_front_door_architecture_research.md) and remains subject to BC Government PIA/STRA, FOIPPA data-residency, and Microsoft licensing/OBO validation.

## Start here

- [README](README.md) — GitHub landing page
- [Repository architecture overview](architecture.md) — high-level planes, invariants, and repository map
- [Agent rules & invariants](AGENTS.md) — repository conventions and non-negotiable constraints
- [Vision](01-vision.md)
- [Hardening review (2026-11-24)](architecture/architecture-hardening-changelog.md) — release gates, evidence and contract gaps
- [Current architecture](02-architecture.md) (executive hub, with TOGAF BDAT domain views, [contracts-v0.md](architecture/contracts-v0.md), and [architecture-registry.json](architecture/architecture-registry.json) under `architecture/`)
- [Architecture decisions](adrs/README.md)
- [Implementation plan](implementation-plan.md) & [TOGAF work packages](work-packages/README.md)
- [Open questions](04-open-questions.md)
- [Secure federated capability MVP](05-mvp-three-domains.md)
- [Architecture principles](06-architecture-principles.md)
- [Diagrams](diagrams/README.md)
- [Capability contract examples](contracts/README.md)
- [Research notes](research/README.md)
- [Opportunities & strategy intake](strategy/07-idea-inventory.md) — idea inventory (`IDEA-X`) and intake triage under [strategy/](strategy/00-planning-session-status.md)
- [Historical lineage](history/README.md)
- Shared source material: local-only, git-ignored `source-material/` (summaries remain in [history/](history/README.md))

## How to use this workspace with Copilot

Use this file as the authoritative entry point and follow links only as needed. A useful opening prompt is:

> Use `00-start-here.md` as the authoritative context. We are iterating the architecture, not starting over. Read only the linked artifacts needed for this question. When we reach a durable conclusion, update the appropriate architecture, decision, diagram, or research file.

Keep current beliefs in `02-architecture.md`, rationale in `adrs/README.md`, unresolved work in `04-open-questions.md`, and provenance in `history/`.
