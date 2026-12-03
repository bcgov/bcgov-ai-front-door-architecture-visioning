# Azure & Microsoft Technology Catalog and Matrix

> **Source of truth:** Derived from [architecture-registry.json](architecture-registry.json) ([CSV export](architecture-registry.csv)), maintained via the `managing-architecture-registry` skill.

## 1. Portfolio Snapshot

| Metric | Count / Value |
|---|---:|
| **Total cataloged technologies** | **27** |
| **By TOGAF BDAT domain** | Application: **12** • Technology: **10** • Data: **4** • Business: **1** |
| **By lifecycle status** | `target`: **8** • `spike_verify`: **11** • `plan_b`: **1** • `deferred`: **7** |
| **Total Private Endpoint (PE) IPs (all stages)** | **17** (**12** in Stage 0/1 + **5** in Stage 2+) |

---

## 2. Technology Catalog by TOGAF BDAT Domain

### Application Domain (TOGAF Phase C — Application / IS)

| ID | Technology / Azure Service | Category | Plane | Status | Trust Zones | PE IPs | ADRs / WPs | Key Notes & Plan B |
|---|---|---|---|---|---|---:|---|---|
| `TECH-002` | **BC.Gov Web App (Azure Container Apps)** | Web Experience | Experience Plane | `target` | Zone 1, Zone 2 | 0 | `ADR-005`, `ADR-012` / `WP-02`, `WP-03` | Confidential BFF; `/bcgovhealthcheck` + circuit breaker; KEDA `min>=2` |
| `TECH-003` | **Microsoft Foundry Hosted Agents (MAF)** | Orchestrator Runtime | Orchestration Plane | `spike_verify` | Zone 1, Zone 2 | 3 | `ADR-009`, `ADR-010`, `ADR-014` / `WP-01A`, `WP-01B`, `WP-02`, `WP-03` | Requires `AIServices` + Standard BYO setup + `Microsoft.App/environments` subnet at creation, post-2026-06-25 project for private ACR; per-session VM billing (allocated vCPU/RAM, idle time billed) favors stateful specialists; Canada Central/East listed for hosted agents (Learn, 2026-11-22); A2A v1.0 is single-turn text-only and requires Responses (see `hosting-profiles` §2.1); Python `agent-framework-foundry-hosting` is prerelease |
| `TECH-004` | **Azure Container Apps (MAF Plan B)** | Orchestrator Fallback | Orchestration Plane | `plan_b` | Zone 1, Zone 2 | 0 | `ADR-014` / `WP-01A`, `WP-01B`, `WP-02` | Empirically validated Nov 2026 (ILB + `external_enabled=true` + `/bcgovhealthcheck`); MAF 1.0 3-layer portability seam; cost-predictable for stateless Zone 1 Front Door routing |
| `TECH-005` | **Microsoft Foundry Prompt Agents** | Domain Specialist | Domain Capability | `spike_verify` | Zone 1, Zone 2 | 0 | `ADR-009`, `ADR-011`, `ADR-014` / `WP-01A`, `WP-02`, `WP-03` | Leaf-only specialists; blocked on shared Hub until `/openai/v1/responses` (`pii-anonymization.xml`) and `ai_agent.enabled` are resolved in `WP-01A` |
| `TECH-006` | **Azure API Management (Zone 1 Spoke AI Gateway)** | MCP & API Gateway | Integration Plane | `spike_verify` | Zone 1 | 1 | `ADR-005`, `ADR-011`, `ADR-013` / `WP-01`, `WP-01A`, `WP-02`–`WP-04` | Spoke-deployed per zone; edge A2A/MCP + `/mcp`; `payloadBytes=0`; `<=15s` CRL; avoid `messages`-only body rewrites |
| `TECH-010` | **Azure Functions / Container Apps (MCP Servers)** | Tool & Workflow Hosting | Integration Plane | `target` | Zone 1, Zone 2 | 1 | `ADR-011` / `WP-02`, `WP-04` | Warm `minInstances>=1`; hosts deterministic tools behind APIM `/mcp` |
| `TECH-016` | **Azure Service Bus (Zone 2+ Consented Escalation)** | Async Escalation | Integration Plane | `deferred` | Zone 2 | 1 | `ADR-006`, `ADR-007` / `WP-05` | Zone 2+ only after explicit consent (Zone 1 uses deep-links + summaries) |
| `TECH-021` | **Microsoft Copilot Studio (Zone 3 Internal Only)** | Internal Employee Agent | Zone 3 Internal | `deferred` | Zone 3 | 0 | `ADR-005`, `ADR-009` / `WP-06` | Restricted to Zone 3 M365/Teams via 1-Turn Swagger 2.0 connectors |
| `TECH-022` | **Microsoft Decision 1.1 (Foundry System One Classifier)** | Intent Classification & Hybrid Gating | Orchestration Plane | `spike_verify` | Zone 1, Zone 2 | 0 | `ADR-010`, `ADR-014` / `WP-01A`, `WP-01B`, `WP-02` | Dedicated `/providers/microsoft/v1/systemone` batched API (~123 ms, $0 output tokens); Front Door routing + specialist deterministic/tool/LLM/human gating |
| `TECH-024` | **Shared Document Processing Platform (consumed capability)** | Document Processing Capability | Domain Capability | `spike_verify` | Zone 2 | 0 | `ADR-009`, `ADR-011` / `WP-04` | Discovered, not built: one maintained headless platform for OCR, classification, extraction, workflow, human review and downstream integration across 400-500 court forms and wider government; async task contract; not yet in operational production; Entra identity and residency evidence required (see `research/document-processing-platform-lessons.md`) |
| `TECH-025` | **Azure Document Intelligence** | OCR & Form Extraction Engine | Domain Capability | `spike_verify` | Zone 2 | 0 | `ADR-011` / `WP-04` | Engine behind the shared platform, not called directly by Front Door agents; custom models need per-form labelling, which limits scale; studio training unavailable in the landing zone |
| `TECH-026` | **Azure Content Understanding (Foundry)** | LLM-based Content Extraction Engine | Domain Capability | `deferred` | Zone 2 | 0 | `ADR-011` / `WP-04` | Successor umbrella with schema-based and zero-shot extraction; not available in Canada at last report; directional benchmark favoured custom OCR+LLM on cost, so re-test |

### Data Domain (TOGAF Phase C — Data)

| ID | Technology / Azure Service | Category | Plane | Status | Trust Zones | PE IPs | Residency | ADRs / WPs | Key Notes |
|---|---|---|---|---|---|---:|---|---|---|
| `TECH-007` | **Foundry IQ (Azure AI Search, Zone 1)** | Capability Registry & Vector RAG | Data Plane | `target` | Zone 1 | 1 | Canada Central | `ADR-004`, `ADR-005`, `ADR-010` / `WP-02`, `WP-03`, `WP-06` | Shared Zone 1 service; Canada Central supports agentic retrieval; Web Knowledge Source (Bing) has separate external data-boundary terms; see [profile](technologies/foundry-iq-azure-ai-search.md) |
| `TECH-008` | **Azure Storage (Zone 1 Signed Bundles & WORM Fallback)** | Skill Store & Static Fallback | Data Plane | `target` | Zone 1 | 2 | Canada Central / East | `ADR-003`, `ADR-012` / `WP-02`, `WP-03` | 1 PE for Zone 1 signed bundles + 1 PE for WORM static fallback (`$web`) |
| `TECH-014` | **Azure Cosmos DB (Stage 2+ Registry & Task/Idempotency)** | Transactional State | Data Plane | `deferred` | Zone 1, Zone 2 | 2 | Canada Central / East | `ADR-006`, `ADR-008`, `ADR-011` / `WP-04`–`WP-06` | Separate accounts per zone; `/domain_id` (registry) & `/task_id` (tasks); 2 PE IPs |
| `TECH-017` | **Foundry IQ (Azure AI Search, Zone 2 & Zone 3 Dedicated Services)** | Vector & Semantic Search | Data Plane | `deferred` | Zone 2, Zone 3 | 2 | Canada Central | `ADR-005` / `WP-05`, `WP-06` | Separate Search services; Zone 2 wrapped by deterministic `sub` filter proxy; see [profile](technologies/foundry-iq-azure-ai-search.md) |

### Technology Domain (TOGAF Phase D — Infrastructure, Identity & Security)

| ID | Technology / Azure Service | Category | Plane | Status | Trust Zones | PE IPs | Residency | ADRs / WPs | Key Notes |
|---|---|---|---|---|---|---:|---|---|---|
| `TECH-001` | **Azure Front Door Premium + WAF + DDoS** | Edge & Load Balancing | Edge / Ingress | `target` | Zone 1, Zone 2 | 0 | Global Edge PoP (FOIPPA check) | `ADR-005`, `ADR-012`, `ADR-013` / `WP-01`, `WP-03`, `WP-04` | Private Link to spoke APIM/ACA/WORM fallback; 10s probes; Tier A/B routes |
| `TECH-027` | **Azure Application Gateway WAF v2 (Regional Public Ingress)** | Regional Edge & Load Balancing | Edge / Ingress | `spike_verify` | Zone 1, Zone 2 | 0 | Canada Central; Canada East DR if approved | `ADR-005`, `ADR-012`, `ADR-013` / `WP-01`–`WP-04` | Defense-in-depth regional L7 ingress before spoke APIM/private ACA; WAF + DRS 2.2, request-body inspection and bot protection; dedicated subnet; public-IP backend routing needs a Public Cloud-team UDR service request; verify direct-bypass prevention and probes |
| `TECH-009` | **Azure Key Vault (Zone 1 & Isolated Security HSM)** | Cryptographic Trust | Control / Security | `target` | Zone 1 | 2 | Canada Central | `ADR-012` / `WP-01`, `WP-01A`, `WP-03` | 1 PE for Zone 1 secrets + 1 PE for isolated Platform Security HSM signing/CRL; `Enforce-GR-KeyVault` requires 90-day expiry |
| `TECH-011` | **Microsoft Entra Agent ID** | Agent Identity | Identity / Control | `spike_verify` | Zone 1, Zone 2, Zone 3 | 0 | Canada / Entra Tenant | `ADR-005`, `ADR-015` / `WP-02`, `WP-05` | 1 Blueprint per zone + distinct `AgentIdentity` per domain (`Q5`) |
| `TECH-012` | **Entra External ID + BC Services Card (OIDC)** | Citizen Identity | Identity / Control | `deferred` | Zone 2 | 0 | Canada / External Tenant | `ADR-005`, `ADR-015` / `WP-05` | Deferred to `WP-05` 2-day identity spike (cross-tenant OBO vs. RFC 8693 Plan B) |
| `TECH-013` | **Azure AI Content Safety (Prompt Shields)** | AI Guardrails | Security Plane | `spike_verify` | Zone 1, Zone 2 | 1 | Canada Central | `ADR-011` / `WP-02`, `WP-03` | Mandatory on all LLM/RAG/MCP boundaries; verify S0 uplift (`>=500 RPS`) in `Q4` |
| `TECH-018` | **Azure Container Registry (Private ACR)** | Container Supply Chain | Platform / Ops | `target` | Zone 1, Zone 2, Zone 3 | 1 | Canada Central | `ADR-005` / `WP-01`, `WP-01A`, `WP-01B`, `WP-02`, `WP-03` | `az acr import` pinned images; public registries blocked; Hosted Agents require post-2026-06-25 project + `azureADAuthenticationAsArmPolicy=enabled` |
| `TECH-019` | **Azure Monitor / App Insights (OpenTelemetry)** | Observability & FinOps | Control / Obs | `target` | Zone 1, Zone 2, Zone 3 | 0 | Canada Central | `ADR-011` / `WP-01B`, `WP-02`–`WP-04` | W3C `traceparent` across A2A/MCP, span links for Service Bus, MAF `enable_sensitive_data=False` default |
| `TECH-020` | **Microsoft Defender for Cloud / XDR for AI & Purview** | Threat Protection & Audit | Security / Gov | `spike_verify` | Zone 1, Zone 2, Zone 3 | 0 | Canada Central / Entra Geo | `ADR-005`, `ADR-008` / `WP-03`, `WP-06` | Verify real-time blocking parity for Hosted Agents & Purview public scope |
| `TECH-023` | **BC Gov AI Services Hub (Shared Model Gateway)** | Shared AI Model Gateway | Integration Plane | `spike_verify` | Zone 1, Zone 2 | 0 | Canada East (`GlobalStandard` — verify Regional) | `ADR-005`, `ADR-009` / `WP-01A`, `WP-01B`, `WP-02` | Shared Hub APIM (`/chat/completions` works via `privatelink`); `ai_agent.enabled=false`; `pii-anonymization.xml` breaks `/responses`; confirm Regional `Standard` & Decision 1.1 |

### Business / Governance Domain (TOGAF Phase B & Control Plane)

| ID | Technology / Service | Category | Plane | Status | Trust Zones | PE IPs | Residency | ADRs / WPs | Key Notes |
|---|---|---|---|---|---|---:|---|---|---|
| `TECH-015` | **Microsoft Agent 365** | Enterprise Agent Governance | Control Plane (Out-of-Band) | `deferred` | Zone 1, Zone 2, Zone 3 | 0 | Entra Tenant Geo (FOIPPA check) | `ADR-008` / `WP-06` | Out-of-band inventory/risk only; deferred to `WP-06` pending FOIPPA/licensing |

---

## 3. Private Endpoint IP Budget Check (`/24` Landing Zone)

- **Stage 0 / Stage 1 PE IPs (`12`):** Foundry (`3`) + Spoke APIM Z1 (`1`) + Foundry IQ / Azure AI Search Z1 (`1`) + Storage Z1 & WORM Fallback (`2`) + Key Vault Z1 & Security HSM (`2`) + Functions/MCP (`1`) + Content Safety (`1`) + Private ACR (`1`) — *plus any additional PEs created by Foundry "standard setup" (separate Storage/Search/Cosmos if enabled)*.
- **Stage 2+ Additional PE IPs (`5`):** Cosmos DB (`2`) + Zone 2/3 Foundry IQ / Azure AI Search (`2`) + Zone 2 Service Bus (`1`).
- **Action (`WP-01`):** Because each subnet loses 5 reserved Azure IPs and Foundry/ACA/APIM require dedicated subnets, file for a **second `/24`** before Stage 1 pilot.
