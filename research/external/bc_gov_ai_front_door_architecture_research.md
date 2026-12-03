# BC.Gov AI Front Door: Microsoft & Azure Federated Agent Architecture Research

**Date:** November 2026  
**Scope:** Public-facing federated government AI agent ecosystem on Azure and Microsoft platforms  
**Evidence Standard:** Primary Microsoft Learn, Azure Architecture Center, and official service documentation current as of November 2026

---

## Table of Contents

1. [Executive Conclusion](#1-executive-conclusion)
2. [Challenging the Architectural Hypothesis](#2-challenging-the-architectural-hypothesis)
3. [Recommended Logical Architecture](#3-recommended-logical-architecture)
4. [Recommended Microsoft Technical Architecture](#4-recommended-microsoft-technical-architecture)
5. [Federated Progressive-Disclosure Model](#5-federated-progressive-disclosure-model)
6. [Product Responsibility Matrix](#6-product-responsibility-matrix)
7. [Architecture Decision Records (ADRs)](#7-architecture-decision-records-adrs)
8. [Identity, Privacy, Security & Resilience](#8-identity-privacy-security--resilience)
9. [Proposed YAML Capability-Manifest Schema](#9-proposed-yaml-capability-manifest-schema)
10. [Recommended MVP: 3-Day Prototype vs. Production Pilot](#10-recommended-mvp-3-day-prototype-vs-production-pilot)
11. [Open Questions for Microsoft Architecture Review](#11-open-questions-for-microsoft-architecture-review)
12. [Sources](#12-sources)

---

## 1. Executive Conclusion

Microsoft’s most defensible target architecture for a public-facing **BC.Gov AI Front Door** as of November 2026 is a **custom-fronted, Azure-hosted federated architecture** anchored by **Microsoft Foundry Agent Service** (using Hosted Agents for deterministic/hybrid orchestration and Prompt Agents for bounded domain specialists), **Azure AI Search + Cosmos DB** for a custom semantic capability registry, **Azure API Management (AI Gateway)** as the mandatory MCP and tool control point, and **Microsoft Entra Agent ID + Microsoft Agent 365** strictly in the **identity, governance, and observability control plane**—not the public request path.

### What Is Confirmed
* **Agent 365 is a governance/control plane, not a public runtime discovery router:** Microsoft explicitly positions Agent 365 as an identity-first control plane (inventory, ownership, lifecycle, Defender/Purview signals, and Copilot Credit cost visibility) built on Microsoft Entra and the Microsoft 365 admin center. *(Confirmed Microsoft guidance)*
* **Dynamic semantic shortlisting is an official Azure pattern:** The Azure Architecture Center’s *Dynamic AI Agents at Scale* pattern explicitly recommends using **Azure AI Search** as a semantic cache/index to shortlist candidate agents before invoking an LLM, keeping per-request token consumption bounded as agent counts scale. *(Confirmed Microsoft guidance)*
* **A2A v1.0 and MCP are supported in Foundry Agent Service:** Foundry Agent Service supports **A2A v1.0 (GA)** for agent-to-agent delegation, **MCP** for agent-to-tool integration, and **Toolboxes** (managed MCP endpoints) for curating and sharing tools across agents. *(Supported product capability)*
* **APIM is the primary MCP governance gateway:** Azure API Management natively exposes REST APIs as remote MCP servers (Streamable HTTP `/mcp`) and governs existing MCP servers with policy enforcement, auth, and telemetry. *(Supported product capability)*
* **Entra Agent ID replaces service principals for agents:** Microsoft explicitly warns against using traditional service principals or regular user accounts for AI agents, prescribing **Entra Agent ID** (`#Microsoft.Graph.AgentIdentity`) provisioned via **Agent Identity Blueprints** (one blueprint per trust boundary). *(Confirmed Microsoft guidance)*

### What Remains Uncertain
* **Agent 365 data residency vs. Canadian/BC sovereignty:** Microsoft Learn explicitly notes that while Foundry data residency follows the selected Azure region (e.g., Canada Central), **Agent 365 data residency follows the Microsoft Entra tenant’s storage location**, meaning inventory, analytics, and governance telemetry may cross boundaries depending on tenant configuration. *(Unresolved)*
* **Agent 365 public-facing licensing and scope:** Agent 365 is GA for Commercial on a per-user basis (with M365 E5/E7 or standalone licensing) and is deeply tied to Microsoft 365 Copilot/admin experiences. Its commercial licensing and telemetry coverage for purely anonymous, public-facing Azure-hosted citizen agents without M365 user licenses requires direct Microsoft validation. *(Unresolved)*
* **Standardized capability-manifest schema:** Microsoft does not ship a universal, government-grade YAML capability manifest schema that unifies agents, deterministic APIs, forms, and human escalation services; A2A Agent Cards cover agent endpoints, while Azure API Center covers API/MCP discovery. *(Custom design recommendation)*

### What Should Not Be Claimed Yet
* Do **not** claim that the **Agent 365 Registry** can serve as a low-latency, public-facing semantic routing engine for citizen intent discovery.
* Do **not** claim that **recursive LLM-to-LLM delegation** is superior to deterministic routing for high-volume or legally sensitive government triage. Microsoft’s own architecture guidance warns that dynamic/generative orchestration introduces variance and recommends deterministic code/workflow routing where precision and compliance are required.
* Do **not** claim that **Copilot Studio** alone is an appropriate primary front door for a federated, multi-ministry public government ecosystem with custom BC Services Card (BCSC) OIDC assurance levels and strict zero-trust isolation.

---

## 2. Challenging the Architectural Hypothesis

Before adopting the proposed design, several core assumptions must be stress-tested against Microsoft’s guidance and distributed-systems reality:

1. **Recursive agent delegation vs. deterministic routing:** Pure recursive LLM delegation (Front Door LLM → Domain LLM → Specialist LLM) compounds latency, token cost, and hallucination/misrouting risk. **Challenge:** Use a **hybrid router**—deterministic rules/keyword/intent-classifier + Azure AI Search semantic shortlisting for the first hop, falling back to an LLM only for ambiguous or multi-intent citizen queries. *(Confirmed Microsoft guidance / Custom design recommendation)*
2. **Is "agent" the right unit of discovery?** No. Citizens do not care if a task is solved by an LLM agent, a deterministic web form, a static authoritative webpage, or a human call center. **Challenge:** The registry must model **Capabilities**, where `invocation_protocol` can be `a2a_agent`, `deterministic_workflow`, `web_form_redirect`, `authoritative_content`, or `human_service`. *(Custom design recommendation)*
3. **MCP vs. A2A:** Do not use MCP for agent-to-agent delegation. Microsoft aligns with the emerging standard split: **MCP** is for **agent-to-tool/data** (JSON-RPC 2.0 over Streamable HTTP), while **A2A v1.0** is for **agent-to-agent** delegation. Note that Foundry allows wrapping an A2A endpoint inside a Foundry Toolbox exposed as an MCP tool to the calling agent, which blurs the line operationally—keep the logical boundary strict. *(Supported product capability)*
4. **Fine-tuned domain models vs. general models + RAG/skills:** Fine-tuning domain models per ministry creates massive maintenance, evaluation, and drift overhead. Strong frontier/general models paired with progressive-disclosure instructions, authoritative RAG (Azure AI Search), and deterministic tools are vastly more maintainable; fine-tuning is only justified for narrow, high-volume classification/routing tasks. *(Reasonable architectural inference)*
5. **Copilot Studio + Foundry coexistence:** Allowing ministries to build public-facing specialists in both Copilot Studio and Foundry creates governance, identity, and UX fragmentation. **Challenge:** Standardize public-facing citizen agents on **Microsoft Foundry Agent Service** (with custom/hosted orchestration), and restrict **Copilot Studio** to internal employee-facing M365/Teams agents or narrowly scoped ministry FAQ bots that do not require complex BCSC delegated auth. *(Reasonable architectural inference)*

---

## 3. Recommended Logical Architecture

The logical architecture enforces a strict separation between the **Public Request Path** (stateless, zero-trust, low-latency, progressive disclosure) and the **Governance & Control Plane** (Agent 365, Entra Agent ID, Defender, Purview).

```mermaid
flowchart TB
    subgraph PublicZone["Trust Zone 1 & 2: Public / Authenticated Citizen"]
        Citizen["Citizen (Web / Mobile / Accessibility)"]
        IdP["BC Services Card / Entra External ID (OIDC)"]
    end

    subgraph RequestPath["Runtime Request Path (Data & Integration Plane)"]
        Edge["Edge Gateway (WAF / DDoS / Rate Limit)"]
        FD["BC.Gov Front Door Orchestrator (Hybrid: Rules + Semantic + LLM)"]
        Reg["Federated Capability Registry (Semantic Index + Signed Manifests)"]
        
        subgraph Domains["Federated Domain Front Doors"]
            CourtsFD["Courts Domain Front Door"]
            HousingFD["Housing Domain Front Door"]
            BenefitsFD["Benefits Domain Front Door"]
        end

        subgraph Specialists["Domain Specialists & Deterministic Services"]
            SC["Small Claims Specialist Agent"]
            DetForm["Deterministic Forms / APIs"]
            Human["Human Escalation / Case Mgmt"]
        end

        ToolGW["MCP & API Tool Gateway (Policy, Auth, Allow-List)"]
        Sys["Ministry Systems of Record (JUSTIN, CSB, Housing, etc.)"]
    end

    subgraph ControlPlane["Governance, Identity & Observability Control Plane"]
        A365["Microsoft Agent 365 (Inventory, Ownership, Risk)"]
        Entra["Microsoft Entra Agent ID (Blueprints & Ephemeral IDs)"]
        Sec["Defender for AI & Purview (Threat Detection, Audit, DLP)"]
        Obs["OpenTelemetry / Azure Monitor / Eval Pipeline"]
    end

    Citizen --> Edge
    Citizen -. "Step-up Auth (Zone 2)" .-> IdP
    Edge --> FD
    FD <--> Reg
    FD --> CourtsFD & HousingFD & BenefitsFD
    CourtsFD --> SC & DetForm & Human
    SC --> ToolGW
    ToolGW --> Sys

    ControlPlane -. "Governs, Attests & Monitors (Out-of-Band)" .-> RequestPath
```

---

## 4. Recommended Microsoft Technical Architecture

```mermaid
flowchart LR
    subgraph EdgeLayer["Edge & Ingress (Request Path)"]
        AFD["Azure Front Door + WAF + DDoS"]
        WebApp["BC.Gov Web App (Azure Container Apps)"]
        ExtID["Entra External ID (Federated to BC Services Card)"]
    end

    subgraph OrchestrationLayer["Foundry & Orchestration (Request Path)"]
        FD_Orch["BC.Gov Front Door (Foundry Hosted Agent / MAF)"]
        Dom_Orch["Domain Front Doors (Foundry Prompt / Hosted Agents)"]
        Spec_Agent["Specialist Agents (Foundry Agent Service + A2A v1.0)"]
    end

    subgraph DiscoveryData["Discovery & Knowledge (Data Plane)"]
        AISearch["Azure AI Search (Capability Index + Authoritative RAG)"]
        Cosmos["Azure Cosmos DB (Signed Manifests + Session State)"]
        Blob["Azure Storage (Versioned AGENT.md / SKILL.md / Refs)"]
    end

    subgraph IntegrationLayer["Tool & Workflow Plane (Integration Plane)"]
        APIM["Azure API Management (AI Gateway + Remote MCP Servers)"]
        Funcs["Azure Functions / Container Apps (MCP Servers)"]
        SB["Azure Service Bus / Event Grid (Async Escalation & Events)"]
    end

    subgraph GovPlane["Control, Security & Observability Plane"]
        EntraID["Microsoft Entra Agent ID (1 Blueprint per Trust Boundary)"]
        A365["Microsoft Agent 365 (M365 Admin Registry & Cost/Risk)"]
        DefPur["Defender for Cloud / XDR for AI + Microsoft Purview"]
        Mon["Azure Monitor / App Insights (OpenTelemetry)"]
    end

    AFD --> WebApp
    WebApp -. "OIDC PKCE" .-> ExtID
    WebApp --> FD_Orch
    FD_Orch <--> AISearch
    FD_Orch <--> Cosmos
    FD_Orch -- "A2A v1.0 / Invocations" --> Dom_Orch
    Dom_Orch -- "A2A v1.0" --> Spec_Agent
    Spec_Agent --> Blob
    Spec_Agent -- "Streamable HTTP /mcp" --> APIM
    APIM --> Funcs
    Spec_Agent --> SB

    EntraID -. "Managed / Ephemeral Tokens" .-> OrchestrationLayer
    EntraID -. "Token Validation" .-> APIM
    A365 -. "Inventory & Lifecycle" .-> OrchestrationLayer
    DefPur -. "Runtime Protection & Audit" .-> OrchestrationLayer
    Mon -. "Traces & Evals" .-> OrchestrationLayer
```

---

## 5. Federated Progressive-Disclosure Model

Progressive disclosure minimizes token bloat and prompt-injection surface by loading only compact metadata at discovery time, deferring full instructions (`AGENT.md` / `SKILL.md`), authoritative references, and MCP tool schemas until a specific specialist and task are selected.

```mermaid
sequenceDiagram
    autonumber
    participant C as Citizen
    participant FD as BC.Gov Front Door
    participant Reg as Capability Registry (AI Search + Cosmos)
    participant CFD as Courts Front Door
    participant SC as Small Claims Specialist
    participant Store as Skill & Ref Store (Blob/Git)
    participant GW as APIM MCP Gateway
    participant H as Human Escalation (Service Bus)

    C->>FD: "My contractor took $8,000 and never finished my deck."
    FD->>Reg: Semantic search (compact YAML manifests only, top-k=5)
    Reg-->>FD: Returns Courts manifest (id: bc.courts, confidence: 0.92)
    Note over FD: No specialist tools or instructions loaded yet.
    FD->>CFD: Typed A2A handoff (intent, minimal sanitized context, trust_zone=public)
    CFD->>Reg: Domain-scoped search (Courts registry manifests)
    Reg-->>CFD: Returns Small Claims manifest (bc.courts.small_claims) + CRT exclusion check
    Note over CFD: Checks $8,000 > $5,000 CRT limit -> confirms Small Claims ($5k-$35k).
    CFD->>SC: A2A delegation (task_id, scoped context)
    SC->>Store: Fetch Small Claims AGENT.md + "filing_claim" SKILL.md
    Store-->>SC: Returns versioned, signed instructions
    SC->>Store: Retrieve authoritative references (Small Claims Rules, fee schedule)
    SC->>GW: Connect to approved MCP server (bc-courts-forms-mcp) with Entra Agent ID
    GW-->>SC: Expose ONLY "get_form_checklist" & "estimate_filing_fee" tools
    SC-->>FD: Structured response + form links + next steps
    alt High-risk / Legal Advice Requested / Low Confidence
        SC->>H: Publish escalation event (case summary, no unverified PII)
        H-->>C: Warm handoff to Court Registry / Clicklaw / Justice Access Centre
    else Standard Guidance
        FD-->>C: Clear guidance with authoritative citations
    end
```

### Progressive Disclosure: Benefits vs. Risks
* **Benefits:** Bounded token usage regardless of total government capabilities; reduced tool-selection confusion; smaller prompt-injection blast radius (unselected MCP tool descriptions never enter the LLM context).
* **Risks:**
  * **Routing accuracy:** Compact manifests may lack edge-case nuance—mitigated by explicit `exclusions` fields and clarification prompts.
  * **Latency:** Multi-hop discovery adds round-trips—mitigated by deterministic first-hop caching.
  * **Stale metadata:** Mitigated by GitOps CI/CD publishing pipelines that update the manifest and semantic index atomically. *(Reasonable architectural inference)*

---

## 6. Product Responsibility Matrix

| Product / Component | Purpose | Plane | Public-Facing Suitability | Maturity / Status (Nov 2026) | Key Constraints |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Microsoft Foundry Agent Service** | Hosts Prompt Agents, Hosted Agents (containers), Toolboxes, and A2A v1.0 endpoints. | Request / Data | **High** (via custom web app / APIM) | GA (A2A v1.0 GA; v0.3 preview) | Data residency follows selected Azure region (e.g., Canada Central). |
| **Microsoft Agent 365** | Centralized agent inventory, ownership, lifecycle, Defender/Purview risk view, Copilot Credit tracking. | Control / Observability | **Control Plane Only** (Not for public runtime routing) | GA (Commercial per-user; Shadow AI preview) | Data residency follows Entra tenant geography; M365 licensing tied to user seats. |
| **Microsoft Entra Agent ID** | First-class non-human agent identities (`AgentIdentity`) & Blueprints; OBO and autonomous tokens. | Control / Identity | **High** (Backend workload & OBO auth) | GA / Active | Must use 1 blueprint per trust boundary to prevent credential blast radius. |
| **Microsoft Copilot Studio** | Low-code agent authoring, topics, and M365/Teams publishing. | Request / Dev | **Limited** (Supports anonymous & Generic OAuth 2) | GA | Anonymous mode restricts to public data; less suitable for complex federated zero-trust routing. |
| **Azure AI Search** | Semantic capability shortlisting (registry index) and authoritative RAG grounding. | Data | **High** | GA | Must enforce strict index/document security trimming to prevent internal leakage. |
| **Azure API Management (AI Gateway)** | Remote MCP server hosting/proxying, REST-to-MCP wrapping, OAuth/JWT validation, rate limiting. | Integration / Request | **High** (Mandatory gateway) | GA (Streamable HTTP `/mcp`) | Deprecated HTTP+SSE transport should not be used. |
| **Azure Container Apps / Functions** | Hosts custom orchestrators (MAF), custom MCP servers, and deterministic microservices. | Request / Integration | **High** | GA | Ephemeral execution isolation recommended per session. |
| **Azure Cosmos DB** | Stores signed YAML/JSON capability manifests, registry state, and conversation checkpoints. | Data | **High** | GA | Requires strict TTL and PII minimization policies for public sessions. |
| **Azure Service Bus / Event Grid** | Asynchronous human escalation queues, case-management handoffs, and registry update events. | Integration | **High** | GA | Decouples synchronous chat from ministry legacy systems. |
| **Microsoft Defender (XDR / Cloud for AI)** | AI agent discovery, posture management, real-time threat blocking, prompt-injection alerts. | Control / Security | **High** | GA / Active | Cloud agent onboarding requires Agent 365; Copilot Studio real-time protection needs M365 connector. |
| **Microsoft Purview** | Audit logging of agent activity, DLP, sensitivity labels, compliance reporting. | Control / Governance | **Moderate** (Strongest in M365; check Azure scope) | GA | Verify Purview coverage for anonymous public Foundry sessions vs. M365 users. |
| **Azure Front Door + WAF + DDoS** | Global edge ingress, Layer 7 WAF, bot/abuse mitigation, TLS termination. | Request / Edge | **High** (Mandatory) | GA | Essential for protecting public LLM endpoints from token-exhaustion DDoS. |
| **Entra External ID (+ BCSC OIDC)** | Citizen authentication (Zone 2) via OIDC federation to BC Services Card. | Identity | **High** | GA | Requires BC Government identity assurance mapping (e.g., LoA 2/3). |
| **Microsoft Graph / Dataverse / Fabric** | Graph: Entra Agent ID provisioning. Dataverse: Case mgmt / Copilot Studio state. Fabric: Offline analytics. | Control / Data | **Indirect** (Backend only) | GA | Never expose Graph or internal Dataverse tables directly to Zone 1/2 public agents. |

---

## 7. Architecture Decision Records (ADRs)

### ADR-01: Role of Microsoft Agent 365
* **Decision:** Use **Microsoft Agent 365** strictly as the **enterprise governance, inventory, and security control plane**, never as the runtime semantic capability registry for the public BC.Gov Front Door. *(Confirmed Microsoft guidance)*
* **Rationale:** Agent 365 is designed for IT/security administrators to inventory agents, assign owners, review Defender/Purview risk signals, and track Copilot Credits. It is not a low-latency, public-facing semantic router. Runtime discovery will be served by a dedicated **Azure AI Search + Cosmos DB** registry, with CI/CD pipelines synchronizing every published agent’s metadata and Entra Agent ID into Agent 365 for governance. *(Custom design recommendation)*

### ADR-02: Microsoft Foundry vs. Copilot Studio for Public-Facing Agents
* **Decision:** Standardize the public-facing BC.Gov Front Door and federated domain/specialist agents on **Microsoft Foundry Agent Service** (Hosted + Prompt Agents). Restrict **Copilot Studio** to internal employee-facing M365/Teams agents (Zone 3). *(Reasonable architectural inference)*
* **Rationale:** While Copilot Studio supports anonymous web chat and Generic OAuth 2, Foundry provides full architectural control over custom hybrid orchestration, A2A v1.0 federation, regional Azure data residency, APIM MCP governance, and granular Entra Agent ID trust boundaries.

### ADR-03: Central Governance vs. Federated Runtime Registry
* **Decision:** Implement a **centrally governed, domain-owned federated registry**. Ministries author and version their own capability manifests in Git repositories; a central validation pipeline verifies schemas, signatures, and security policies before publishing to the shared Azure AI Search index. *(Custom design recommendation)*
* **Rationale:** Prevents the central team from becoming a bottleneck while eliminating unmanaged shadow manifests and poisoned metadata.

### ADR-04: Hybrid Routing Over Pure Recursive LLM Delegation
* **Decision:** Use **deterministic rules + semantic shortlisting (Azure AI Search)** for initial routing, reserving LLM reasoning for ambiguous queries and specialist execution. *(Confirmed Microsoft guidance)*
* **Rationale:** Reduces latency, cost, and stochastic misrouting; ensures hard legal boundaries (e.g., CRT vs. Small Claims monetary thresholds) are enforced deterministically.

### ADR-05: MCP and Tool Governance
* **Decision:** Mandate that **all** specialist-to-tool traffic traverses **Azure API Management (AI Gateway)** using Streamable HTTP (`/mcp`). Direct agent-to-backend connections are prohibited. *(Supported product capability / Custom design recommendation)*
* **Rationale:** Centralizes JWT/Entra Agent ID validation, rate limiting, schema validation, allow-listing, and audit logging.

### ADR-06: Strict Separation of Public (Zone 1/2) and Internal (Zone 3) Trust Boundaries
* **Decision:** Enforce physical and cryptographic separation between public-facing agents and internal employee agents using **distinct Entra Agent Identity Blueprints** (one blueprint per trust boundary), separate Azure AI Search indexes, and separate APIM products. *(Confirmed Microsoft guidance)*
* **Rationale:** Prevents prompt-injection or confused-deputy attacks on a public agent from ever pivoting into Protected B / internal BC Government data.

---

## 8. Identity, Privacy, Security & Resilience

### Three-Zone Trust Model
1. **Zone 1 (Anonymous Public Citizen):** No citizen identity. Agents run with a **Zone 1 Entra Agent Identity** scoped strictly to public read-only RAG indexes and public read-only MCP tools (e.g., fee estimators, form lookups). Zero access to internal or personal data.
2. **Zone 2 (Authenticated Citizen):** Citizen authenticates via **BC Services Card (OIDC)** federated through Entra External ID. The specialist agent operates in **Interactive (OBO) mode**, propagating the citizen's verified claims and assurance level (e.g., LoA 3) to APIM. Authorization is re-evaluated at every delegation hop; the agent never holds standing application-level access to other citizens' records.
3. **Zone 3 (Government Employee):** Internal Entra ID user. Separate Entra Agent Blueprint, separate Foundry project, and separate M365/Purview boundary.

### Canadian / BC Privacy & Legal Review Questions
> **Note:** Do not treat these as legal conclusions; they require formal BC Government PIA/STRA and OCIO/Legal review.

1. Does **FOIPPA** permit Agent 365 governance metadata/telemetry to reside outside Canada if the Entra tenant’s default geography is non-Canadian?
2. What data-minimization and zero-retention configurations are required for Foundry model deployments in Canada Central/East when citizens inadvertently paste personal health or legal details into Zone 1 anonymous chat?
3. What level of **human-in-the-loop (HITL)** attestation is legally required before an agent can submit a court filing or benefits application on behalf of a citizen?

### Zero-Trust Security & Resilience Controls
* **Prompt Injection & Poisoned Registries:** Capability manifests, `AGENT.md`, and `SKILL.md` files must be **cryptographically signed** in CI/CD; runtime loaders reject unsigned or tampered artifacts. APIM enforces strict JSON schema validation on all MCP tool inputs/outputs.
* **Confused Deputy & Excessive Agency:** Enforce per-blueprint Entra Agent IDs, just-in-time MCP tool exposure (only tools declared in the active skill), and **mandatory human approval gates** for any state-changing/write action.
* **Resilience & Common-Mode Failures:** Because cloud/LLM outages can cascade, design **graceful degradation**: if the LLM orchestrator fails or rate-limits, the Front Door falls back to deterministic Azure AI Search keyword/intent links to authoritative BC.Gov web pages and phone numbers.

---

## 9. Proposed YAML Capability-Manifest Schema

```yaml
schema_version: "1.0"
id: "bc.gov.mag.csb.small-claims"
name: "BC Small Claims Court Assistant"
description: "Guides citizens through BC Small Claims Court procedures for disputes between $5,001 and $35,000, including filing forms, fees, and hearing preparation."
owner:
  ministry: "Ministry of Attorney General"
  branch: "Court Services Branch"
  contact_group: "csb-digital-services@gov.bc.ca"
  entra_sponsor_id: "00000000-0000-0000-0000-000000000000"
jurisdiction: "British Columbia, Canada"
parent_domain: "bc.gov.courts"
status: "active" # draft | active | deprecated | suspended
version: "1.2.0"

discovery:
  supported_intents:
    - "file a small claims lawsuit"
    - "respond to a notice of claim"
    - "estimate small claims filing fees"
    - "prepare for a settlement conference"
  exclusions:
    - "disputes $5,000 or less (route to Civil Resolution Tribunal)"
    - "disputes over $35,000 (route to BC Supreme Court)"
    - "legal advice or outcome prediction (escalate to human/Clicklaw)"
  audience: ["citizen", "small_business"]
  classification: "public" # public | authenticated_citizen | internal_employee

security:
  trust_zone: "zone_1_public"
  authentication_required: false
  min_assurance_level: "none" # none | bcsc_loa2 | bcsc_loa3 | idir
  entra_agent_blueprint_id: "11111111-1111-1111-1111-111111111111"
  applicable_policies:
    - "BC-FOIPPA-Public-No-PII-Storage"
    - "BC-Courts-No-Legal-Advice-Guardrail"

invocation:
  protocol: "a2a_v1" # a2a_v1 | deterministic_api | web_form_redirect | human_service
  endpoint: "https://courts-agents.bcgov.azure.net/a2a/small-claims"
  instructions_ref: "https://registry.bcgov.azure.net/skills/small-claims/v1.2.0/AGENT.md"
  allowed_mcp_servers:
    - "https://apim.bcgov.azure.net/courts-forms-mcp/mcp"
  input_schema_ref: "https://registry.bcgov.azure.net/schemas/small-claims-in-v1.json"
  output_schema_ref: "https://registry.bcgov.azure.net/schemas/small-claims-out-v1.json"

human_escalation:
  required_triggers:
    - "citizen requests legal advice"
    - "routing confidence < 0.75"
    - "accessibility or urgent court deadline today"
  handoff_channel: "service_bus_queue"
  fallback_contact: "BC Court Services Branch / Clicklaw (1-800-663-7867)"

attestation:
  approved_by: "CSB Director of Digital Services"
  approved_at: "2026-11-01T00:00:00Z"
  sha256_signature: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
```

---

## 10. Candidate Secure Federated Capability MVP

Select the minimum number of distinct services needed to prove a secure, scalable platform—not to select ministries in advance. The proof should cover discovery and execution across authoritative knowledge, AI-assisted form filling, deterministic APIs/workflows, A2A agents, MCP tools, and human escalation. The earlier three-domain set was a scenario for comparison, not an evidence-based ranking:

1. **Courts / Small Claims** is the evidence-backed seed because it has prior Small Claims work and a known CRT boundary.
2. **Housing / Residential Tenancy** is an illustrative candidate for cross-domain routing and deterministic rules; citizen volume, owner readiness, and operational evidence remain unverified.
3. **Benefits / Income Assistance** is an illustrative candidate for sensitive-topic escalation and a possible Zone 2 boundary; it requires comparative selection and service-owner evidence.

Document candidate need, service volume, accountable owners/SMEs, authoritative content, bounded workflows, human escalation, measurable outcomes, and privacy/security suitability before choosing the remaining domains.

### Three-Day Architectural / Demo Prototype
* **Goal:** Prove progressive disclosure, semantic shortlisting, and A2A handoff end-to-end.
* **Components:** Single Foundry project (Canada Central), 1 Front Door Hosted Agent (Python/MAF), Small Claims plus the minimum number of evidence-selected comparison Prompt Agents, local/Cosmos JSON manifest store + Azure AI Search index, 1 APIM instance wrapping mocked Azure Functions MCP servers appropriate to the selected scenarios.
* **Mocked:** BCSC authentication (simulated claims), human escalation (logs to console/mock ticket), ministry backend databases.
* **Demo Success Criteria:** Citizen asks an ambiguous question (*"landlord kept my $6,000 deposit"*) → Front Door shortlists Housing + Courts → clarifies jurisdiction → delegates to specialist → loads `SKILL.md` on demand → invokes only the relevant MCP tool.

### Responsible Production Pilot (Zone 1 Public Read-Only First)
* **Scope:** Public-facing (Zone 1) guidance and form/fee assistance begins with **Small Claims**. Add other services only after they are evidence-selected and their owners, content, human escalation, privacy and security gates are documented.
* **Production Integrations:** Real authoritative BC.Gov web/PDF RAG pipelines; real APIM MCP gateways; real Service Bus escalation to human contact centers; Entra Agent ID with separate blueprints per domain; Defender for Cloud AI threat protection; OpenTelemetry tracing to Azure Monitor.
* **Evaluation & Security Gates:**
  * **Routing Evaluation Set:** 200+ golden citizen utterances (including adversarial prompts, out-of-scope queries, and boundary cases like $4,900 vs. $5,100 claims) requiring >95% routing precision and 0% unauthorized tool invocation.
  * **Red Teaming:** Automated + manual indirect prompt-injection testing against RAG documents and MCP responses prior to launch.
  * **Deployment Stages:** Internal BC.Gov staff alpha → Controlled public beta (feature-flagged on BC.Gov) → General public availability with automated circuit breakers to static search fallback.

---

## 11. Open Questions for Microsoft Architecture Review

1. **Agent 365 Data Residency & Canadian Sovereignty:** Our Foundry resources will reside in Canada Central, but Microsoft Learn notes that Agent 365 inventory, analytics, and governance data follow the Microsoft Entra tenant’s storage location. Can Microsoft confirm the exact telemetry fields sent from Foundry to Agent 365 and guarantee that zero citizen prompt/response payloads leave Canada?
2. **Agent 365 Licensing for Public-Facing Azure Agents:** Agent 365 is licensed per user in Commercial M365 plans. What is the exact licensing model for governing autonomous/public-facing Foundry agents serving anonymous citizens who do not hold M365 licenses?
3. **Entra Agent ID + Entra External ID (BCSC OIDC) OBO Flow:** Does Entra Agent ID natively support On-Behalf-Of (OBO) token exchange when the upstream user identity is federated from an external government OIDC provider (BC Services Card) via Entra External ID, rather than an internal workforce Entra ID account?
4. **Foundry Toolboxes vs. Azure API Management:** Both Foundry Toolboxes and APIM expose managed MCP endpoints. What is Microsoft’s recommended boundary between them in an enterprise multi-ministry deployment—should APIM sit behind Foundry Toolboxes, or should agents call APIM directly?
5. **Defender Real-Time Blocking for Foundry Hosted Agents:** Microsoft Learn details Defender real-time protection and M365 connector requirements for Copilot Studio. What is the exact parity of real-time runtime blocking (not just post-hoc alerting) for custom Foundry Hosted Agents serving public web traffic?

---

## 12. Sources

1. **Microsoft Learn — Agent architecture components** (May 19, 2026): https://learn.microsoft.com/en-us/agents/architecture/components-of-agent-architecture
2. **Microsoft Tech Community — Agent365: The Identity-First Control Plane for Scalable AI Agents** (May 14, 2026 — *secondary evidence*): https://techcommunity.microsoft.com/blog/agent-365-blog/agent365-the-identity-first-control-plane-for-scalable-ai-agents/4519921
3. **Microsoft Learn — Microsoft Agent 365 Service Descriptions** (October 1, 2026): https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-agent-365/microsoft-agent-365
4. **Microsoft Learn — Plan your agent identity architecture (Microsoft Entra Agent ID)** (August 14, 2026): https://learn.microsoft.com/en-us/entra/agent-id/how-to-plan-agent-identity-architecture
5. **Microsoft Learn — Microsoft Entra Agent ID key concepts** (November 18, 2026): https://learn.microsoft.com/en-ca/Entra/agent-id/key-concepts
6. **Microsoft Learn — Microsoft Entra Agent ID design patterns** (April 3, 2026): https://learn.microsoft.com/en-us/entra/agent-id/concept-agent-id-design-patterns
7. **Microsoft Learn — What is Microsoft Foundry Agent Service?** (October 26, 2026): https://learn.microsoft.com/en-us/azure/foundry/agents/overview
8. **Microsoft Learn — Connect to an A2A agent endpoint from Foundry Agent Service** (October 28, 2026): https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/agent-to-agent
9. **Microsoft Learn — Microsoft Agent 365 integration with Foundry** (August 26, 2026): https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration
10. **Microsoft Learn — Overview of Microsoft Agent 365** (November 12, 2026): https://learn.microsoft.com/en-us/microsoft-agent-365/overview
11. **Microsoft Learn — Microsoft Agent 365 documentation** (2026): https://learn.microsoft.com/en-us/microsoft-agent-365/
12. **Microsoft Learn — Configure user authentication in Copilot Studio** (October 21, 2026): https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-end-user-authentication
13. **Microsoft Learn — Overview of MCP servers in Azure API Management** (September 11, 2026): https://learn.microsoft.com/en-us/azure/api-management/mcp-server-overview
14. **Microsoft Learn — Expose REST API as MCP server in Azure API Management** (April 30, 2026): https://learn.microsoft.com/en-us/azure/api-management/export-rest-mcp-server
15. **Azure Architecture Center — AI Agent Orchestration Patterns** (February 12, 2026): https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns
16. **Azure Architecture Center — Dynamic AI Agents at Scale Pattern** (2026): https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/ai-agents-at-scale
17. **Microsoft Learn — Enable security for AI agents using Microsoft Defender** (November 10, 2026): https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/get-started-defender-security-for-ai
18. **Microsoft Learn — Protect AI assets from emerging threats and vulnerabilities using Microsoft Defender** (November 17, 2026): https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/defender-security-for-ai