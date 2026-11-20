# AI-Native Government — Architecture Overview

> **Authoritative Entry Point:** [BC-Gov-AI-Front-Door/00-start-here.md](BC-Gov-AI-Front-Door/00-start-here.md) • **Executive Architecture Hub:** [BC-Gov-AI-Front-Door/02-architecture.md](BC-Gov-AI-Front-Door/02-architecture.md)
>
> **Status:** Architecture workbench / planning baseline — subject to BC Government OCIO, PIA/STRA, FOIPPA data-residency, and Microsoft licensing/OBO validation.

This repository is the architecture workbench for the **BC Government AI Front Door**: a federated, progressive-disclosure citizen and external-agent service ecosystem on Microsoft Azure and Microsoft Foundry.

**Core hypothesis:** **Centralized governance, federated discovery, progressive disclosure.**

---

## 1. Architectural Thesis

Citizens (directly or via authorized personal/business AI agents) state an outcome without needing to know which ministry, branch, website, form, or system owns the service:

```text
Citizen (or External AI Agent)
  → BC.Gov Front Door (Experience & Edge + Hybrid Orchestration)
  → Domain Discovery (Runtime Capability Registry)
  → Domain Capability Node / Specialist (Foundry Agent Service via A2A v1.0)
  → Progressive Disclosure (Manifest → AGENT.md / SKILL.md → References → Scoped MCP Tools)
  → Government Systems of Record (via APIM /mcp) or Human Service Escalation
```

### Non-Negotiable Architectural Invariants
- **Two Separate Registries:** The **Runtime Capability Registry** (Git → asymmetrically signed Blob bundles → Azure AI Search; Cosmos DB in Stage 2+) is optimized for live semantic shortlisting and safe delegation. **Microsoft Agent 365** is strictly an out-of-band governance/inventory control plane and is never in the public request path.
- **Strict Protocol Separation:** **A2A v1.0** is used exclusively for agent-to-agent delegation (capped at `<= 2` LLM routing hops per `ADR-014`); **MCP over Streamable HTTP (`/mcp`)** via **Azure API Management (AI Gateway)** is mandatory for agent-to-tool/data access.
- **Trust Boundaries Outside Prompts:** Zone 1 (anonymous public), Zone 2 (authenticated citizen via BC Services Card OIDC + Entra External ID), and Zone 3 (internal government employee) are enforced via separate **Entra Agent Identity Blueprints** and deterministic policy filters—never prompt instructions alone.
- **Zero-Trust & Graceful Degradation:** Capability bundles are asymmetrically signed with Key Vault keys and support `<= 60s` kill-switch revocation. If the LLM orchestrator or Azure AI Search fails, the Front Door falls back to a signed static last-known-good directory.

---

## 2. Five-Plane Architecture

| Plane | Core Components | Responsibility |
|---|---|---|
| **1. Experience & Edge** | Azure Front Door + WAF + DDoS, BC.Gov Web App (ACA), External AI Agent Ingress (A2A v1.0 + signed `agent-card.json`) | Public web/mobile and governed machine-to-machine entry, abuse protection, notice/consent |
| **2. Orchestration & Discovery** | BC.Gov Front Door (Foundry Hosted Agent / MAF), Runtime Capability Registry (Azure AI Search), Domain Capability Nodes | Hybrid routing (rules + semantic shortlisting + LLM fallback), typed A2A v1.0 handoff envelopes |
| **3. Domain Capability** | Foundry Agent Service (Prompt/Hosted Agents), Copilot Studio (Zone 3 internal only), signed `AGENT.md` / `SKILL.md` in Blob Storage, Azure Service Bus | Domain-owned specialist execution, deterministic statutory thresholds, async human escalation |
| **4. Knowledge & Action** | Security-trimmed Azure AI Search RAG indexes, Azure API Management (`/mcp` AI Gateway), Azure Functions / ACA MCP servers, LoB systems | Authoritative BC.Gov content, schema-validated tool execution, case/filing/booking systems |
| **5. Governance & Assurance** | Microsoft Agent 365, Microsoft Entra Agent ID, Microsoft Defender for Cloud / XDR for AI, Purview, Azure Monitor (OpenTelemetry) | Out-of-band agent inventory, non-human identity/OBO, threat detection, DLP, FinOps & tracing |

---

## 3. Progressive Disclosure Contract

To avoid loading every ministry's instructions, forms, and tools into top-level context:

1. **Level 1 — Manifest:** Compact declarative routing metadata indexed in the Runtime Capability Registry.
2. **Level 2 — Capability Instructions:** Detailed scope, exclusions, clarification, handoff, and safety rules (`AGENT.md`, `SKILL.md`) loaded after selection.
3. **Level 3 — References:** Only authoritative legislation, policy, or procedural material required for the active workflow.
4. **Level 4 — Tools:** Only approved, zone-scoped MCP tools exposed via APIM for the selected capability.
5. **Level 5 — Execution & Evidence:** Structured result returned with provenance, uncertainty state, and escalation route.

---

## 4. Trust Boundaries

- **Zone 1 — Anonymous Public:** No citizen PII; Zone 1 Entra Agent Identity Blueprint with least-privilege `AgentIdentity` per domain, restricted to public read-only RAG indexes and public read-only MCP tools.
- **Zone 2 — Authenticated Citizen:** Citizen authenticates via **BC Services Card (OIDC PKCE)** federated through **Entra External ID**. Specialists run in Interactive (OBO) mode; state-changing actions require explicit citizen confirmation.
- **Zone 3 — Government Employee:** Separate internal Entra ID tenant, Entra Agent Identity Blueprint, Foundry project, and M365/Purview/Copilot Studio boundary.

---

## 5. Repository Map

| Path | Contents |
|---|---|
| [AGENTS.md](AGENTS.md) | Repository rules, validation commands, and architectural invariants |
| [BC-Gov-AI-Front-Door/00-start-here.md](BC-Gov-AI-Front-Door/00-start-here.md) | Authoritative workspace entry point |
| [BC-Gov-AI-Front-Door/01-vision.md](BC-Gov-AI-Front-Door/01-vision.md) | Problem statement, desired citizen/agent experience, outcomes, guardrails |
| [BC-Gov-AI-Front-Door/02-architecture.md](BC-Gov-AI-Front-Door/02-architecture.md) | Executive architecture hub & links to TOGAF BDAT views |
| [BC-Gov-AI-Front-Door/03-architecture-decisions.md](BC-Gov-AI-Front-Door/03-architecture-decisions.md) | Architecture Decision Records (`ADR-001` through `ADR-015`) |
| [BC-Gov-AI-Front-Door/04-open-questions.md](BC-Gov-AI-Front-Door/04-open-questions.md) | Open privacy, legal, licensing, and technical spike questions |
| [BC-Gov-AI-Front-Door/05-mvp-three-domains.md](BC-Gov-AI-Front-Door/05-mvp-three-domains.md) | Initial 3-domain MVP scope (Courts, Housing/RTB, Benefits/SDPR) |
| [BC-Gov-AI-Front-Door/06-architecture-principles.md](BC-Gov-AI-Front-Door/06-architecture-principles.md) | Nine authoritative architectural principles |
| [BC-Gov-AI-Front-Door/architecture/](BC-Gov-AI-Front-Door/architecture) | TOGAF BDAT domain docs, `contracts-v0.md`, `technology-catalog.md`, `architecture-registry.json` |
| [BC-Gov-AI-Front-Door/diagrams/](BC-Gov-AI-Front-Door/diagrams) | Ten editable Mermaid (`.mmd`) architecture and sequence diagrams |
| [BC-Gov-AI-Front-Door/capabilities/](BC-Gov-AI-Front-Door/capabilities) | Conceptual YAML capability manifests and typed handoff examples |
| [BC-Gov-AI-Front-Door/implementation-plan.md](BC-Gov-AI-Front-Door/implementation-plan.md) | TOGAF ADM delivery stages & [work-packages/](BC-Gov-AI-Front-Door/work-packages/README.md) (`WP-01`–`WP-06`) |
| [BC-Gov-AI-Front-Door/research/](BC-Gov-AI-Front-Door/research/README.md) | Microsoft/Azure capability research, protocol notes, and assurance references |
| [BC-Gov-AI-Front-Door/history/](BC-Gov-AI-Front-Door/history/README.md) | Preserved architectural lineage and [source-material/](BC-Gov-AI-Front-Door/source-material/README.md) |
