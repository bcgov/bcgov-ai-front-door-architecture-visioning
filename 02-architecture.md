# Current architecture

This architecture is governed by the explicit principles in [06-architecture-principles.md](06-architecture-principles.md), with progressive disclosure as the core scalability mechanism.

> **Review baseline — 2026-11-24:** Proposed target, not enterprise approval or production certification. [ADR-016–018](adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity) distinguish TEST observations from release requirements. [Hardening changelog](architecture/architecture-hardening-changelog.md) records evidence, validation and unresolved gaps.

## Summary

The architecture combines a unified citizen and external-agent experience with a federation of domain-owned capabilities, enforcing a strict separation between the **Public Request Path** (stateless, zero-trust, low-latency, progressive disclosure) and the **Governance & Control Plane** (Microsoft Agent 365, Entra Agent ID, Defender, Purview).

In the target Microsoft/Azure implementation (see [external research](research/external/bc_gov_ai_front_door_architecture_research.md)), the public front door and domain/specialist agents are built on **Microsoft Agent Framework (MAF 1.0)** and run on **Azure Container Apps (Plan B)**, which is proven in the TEST landing zone today; **Microsoft Foundry Agent Service** (Hosted Agents for stateful specialists; Prompt Agents for bounded specialists) is an optional host that stays gated by `WP-01A` (shared Hub has `ai_agent.enabled=false` and a policy blocks team-owned Foundry projects), **Azure AI Search + Azure Cosmos DB** power the runtime semantic capability registry, **Azure API Management (AI Gateway)** mediates all MCP and API tool calls over Streamable HTTP (`/mcp`), and **Microsoft Agent 365** operates strictly out-of-band in the governance control plane.

### TOGAF architecture domain drill-downs (BDAT)

Use this file as the executive synthesis, and drill into the four TOGAF architecture domains for implementation detail:

| TOGAF Domain | Document | Diagram | Focus |
|---|---|---|---|
| **Business (Phase B)** | [business-architecture.md](architecture/business-architecture.md) | [conceptual-architecture.mmd](diagrams/conceptual-architecture.mmd) | Outcome-first discovery across content, workflows, agents, and human services; domain ownership and HITL |
| **Data (Phase C — Data)** | [data-architecture.md](architecture/data-architecture.md) | [data-architecture.mmd](diagrams/data-architecture.mmd) | Runtime registry, zone-partitioned vector DBs, signed skills/refs, session TTL, Agent 365 telemetry |
| **Application / IS (Phase C — App)** | [application-architecture.md](architecture/application-architecture.md) | [information-systems-architecture.mmd](diagrams/information-systems-architecture.mmd) | Agent build/runtime and orchestration selection, shared/headless pattern, MAF on ACA (Foundry optional), Zone 3 Copilot Studio, A2A v1.0 / APIM `/mcp` |
| **Technology (Phase D)** | [technology-architecture.md](architecture/technology-architecture.md) | [technology-landing-zone.mmd](diagrams/technology-landing-zone.mmd) | BC Gov Azure Landing Zone (hub/spoke VNets), Canada Central residency, Entra Blueprints, Defender |

Normative pre-spike contracts live in [contracts-v0.md](architecture/contracts-v0.md), core AI technology profiles (**MAF 1.0**, **ACA vs. Foundry Hosted Agents**, and **Microsoft Decision 1.1**) live under [architecture/technologies/](architecture/technologies/README.md), concrete implementation/runtime patterns (**Know → Decide → Reason**, **ACA Plan B + MAF 1.0 ALZ Deployment**, and **MAF 1.0 Specialist Workflow Sequence**) live under [architecture/patterns/](architecture/patterns/README.md), and the machine-readable technology inventory (status, trust zones, ADRs, work packages, and Private Endpoint IP footprint) is maintained in [architecture-registry.json](architecture/architecture-registry.json) ([Markdown catalog](architecture/technology-catalog.md) • [CSV export](architecture/architecture-registry.csv)) via the `managing-architecture-registry` skill.

## Planes

### 1. Experience & Edge plane

- **Azure Front Door + WAF + DDoS**, with optional regional **Application Gateway WAF v2** defence in depth, protecting approved public endpoints from abuse and routing through verified private backend paths; direct public workload bypass is prohibited
- **BC.Gov Web App (Azure Container Apps)** for human web, mobile, and accessible citizen journeys
- **External AI Agent Ingress (A2A v1.0):** governed machine-to-machine entry point for citizen- and business-authorized AI agents (e.g., Grok, Muse, Duet, Autopilot), returning structured, provenance-preserving responses
- Anonymous (Zone 1) and authenticated (Zone 2 via **Entra External ID** federated to **BC Services Card OIDC PKCE** with delegated consent) journeys
- Clear notice, consent, source provenance, and human contact options

### 2. Orchestration and discovery plane

- **BC.Gov Front Door (MAF 1.0 on ACA Plan B; Foundry Hosted Agent optional — Know → Decide → Reason):** hybrid orchestration fabric combining **deterministic software** (`Python` / `step-rules.json`, 0 LLM calls), **decision intelligence** (**Microsoft Decision 1.1** `/providers/microsoft/v1/systemone` pre-generation routing & post-generation evaluation once Hub-enabled in `WP-01A`, never treated as deterministic), **Azure AI Search** semantic shortlisting, and **generative LLM reasoning** only for genuine ambiguity or nuanced communication (see [Know → Decide → Reason Pattern](architecture/patterns/know-decide-reason-pattern.md)).
- **Runtime Capability Registry (Git → Asymmetrically Signed Blob Bundles → Azure AI Search; Cosmos DB in Stage 2+):** compact manifests for `a2a_v1` agents, `deterministic_api` workflows, AI-assisted form completion/validation, `web_form_redirect`, `authoritative_content`, MCP-backed tools, and `human_service` routes.
- **Domain Capability Nodes & Leaf Specialists:** intermediate domain front doors are deterministic rule/registry nodes (capping synchronous routing at **<= 2 LLM hops** per `ADR-014`); leaf specialists run on **MAF 1.0** (verified live on **ACA Plan B** in `WP-01B`, portable to **Foundry Hosted Agents** via `PORT=8088`).
- **External AI Agent Ingress (Two-Tier A2A + Read-Only MCP):** governed ingress via **edge APIM** (stripping inbound `front-door-envelope/v0`) for Tier A (anonymous cached/structured) and Tier B (verified platforms, with `mTLS` termination and `RFC 9421` verification gated by Q7), plus a signed static `agent-card.json`.
- **Typed handoff envelope (A2A v1.0):** structured context, provenance, consent, identity assurance, and routing rationale. **A2A v1.0** is used strictly for agent-to-agent delegation; **MCP** is reserved for agent-to-tool/data.

### 3. Domain capability plane

- Specialist/SME agents (**MAF 1.0** on ACA Plan B by default; **Foundry Agent Service** only for stateful specialists once `WP-01A` clears, with A2A v1.0 endpoints limited to single-turn text on Foundry; **Copilot Studio** restricted to Zone 3 internal employee M365/Teams scenarios)
- Deterministic workflows, AI-assisted form drafting/validation, and APIs (enforcing schema validation, valid choices/aliases, reviewed FAQs, and hard legal boundaries such as CRT <= $5,000 vs. Small Claims $5,001–$35,000 outside LLM reasoning); generating or prefilling a form is distinct from submitting it
- Versioned, cryptographically signed executable capability packages (`AGENT.md`, `SKILL.md`, machine-deterministic `assets/step-rules.json`, and authoritative `references/`) stored in **Azure Storage (Blob)** via GitOps CI/CD
- Curated evaluation sets, SME feedback loops, traceable response provenance (`source`, `rule`/`skill`, `rule_version`, `llm_calls`), and asynchronous human escalation via **Azure Service Bus / Event Grid**

### 4. Knowledge and action plane

- Authoritative BC.Gov content and legislation in security-trimmed **Azure AI Search** RAG indexes
- **Azure API Management (AI Gateway)** as the mandatory control point exposing REST APIs and **Azure Functions / Container Apps** as remote MCP servers (Streamable HTTP `/mcp`; deprecated HTTP+SSE prohibited)
- Case, filing, booking, payment, notification, and document services
- Existing line-of-business and legacy systems (e.g., CEIS / Court Services Online, Housing, Benefits)

### 5. Governance, identity, and assurance plane (Out-of-Band Control Plane)

- **Microsoft Agent 365:** enterprise agent inventory, ownership, lifecycle, risk posture, and cost visibility (never in the public request path)
- **Microsoft Entra Agent ID:** first-class non-human agent identities (`AgentIdentity`) provisioned via **Agent Identity Blueprints** (one blueprint per trust boundary)
- **Microsoft Defender (XDR / Cloud for AI) & Microsoft Purview:** threat detection, prompt-injection alerts, DLP, and compliance audit
- **Azure Monitor / App Insights (OpenTelemetry):** distributed tracing, routing evaluation, and privacy/security/service-owner accountability

## Two registries, linked but not conflated

### Runtime Capability Registry

Optimized for live discovery and safe delegation. It answers:

- What outcome can this capability provide?
- When should or should not it be selected?
- Which audiences, jurisdictions, languages, and channels does it support?
- Is authentication required, and at what assurance level?
- What classification and environment constraints apply?
- What is its invocation/handoff contract?
- Is it approved and currently healthy?
- What is the human escalation route?

### Enterprise Agent Registry / control plane

Optimized for administration and governance. It answers:

- Which agents exist and where are they hosted?
- Who owns and approves them?
- What identity and permissions do they have?
- What policy, lifecycle, risk, and telemetry information applies?

The registries should share stable identifiers and selected metadata. They serve different purposes and should not be assumed to be the same implementation.

## Progressive-disclosure contract

1. **Level 1 — Manifest:** small, declarative routing metadata is indexed by the parent registry.
2. **Level 2 — Capability instructions:** detailed scope, exclusions, clarification, handoff, and safety instructions load after selection.
3. **Level 3 — References:** only the authoritative material needed for the current workflow loads.
4. **Level 4 — Tools:** only approved tools/resources needed for the task are exposed to the selected capability.
5. **Level 5 — Execution and evidence:** the capability performs or delegates work and returns a structured result with provenance and escalation state.

## Recursive example

`BC.Gov Front Door → Courts Front Door → Provincial Court → Small Claims → responding-to-a-claim skill → rules/forms/case-service tools`

The top-level front door needs enough metadata to discover Courts—not every Small Claims instruction, form, and tool.

## Trust boundaries

- **Zone 1 — Anonymous public:** no citizen identity; agents run under a **Zone 1 Entra Agent Identity Blueprint** with distinct least-privilege `AgentIdentity` registrations per domain, scoped strictly to public read-only RAG indexes and public read-only MCP tools (e.g., fee estimators, form lookups). Zero access to internal or personal data.
- **Zone 2 — Authenticated citizen:** citizen authenticates via **BC Services Card (OIDC)** federated through **Entra External ID**. Specialist agents require an approved delegated flow under ADR-015; native on-behalf-of (OBO) compatibility is unproven. Re-evaluate citizen assurance and resource authorization at every hop; do not trust forwarded claims alone.
- **Zone 3 — Government employee:** internal Entra ID user with a separate Entra Agent Identity Blueprint, separate Foundry project (if Foundry hosting is adopted), and separate M365/Purview/Copilot Studio boundary.

Classification, audience, environment, identity assurance, and approval status must be deterministic registry/policy filters. The model may rank only the candidates it is authorized to consider.

## Resilience and zero-trust controls

- **Asymmetric signing & kill-switch revocation:** Capability manifests, `AGENT.md`, and `SKILL.md` release bundles are signed with **Key Vault-protected asymmetric keys** in GitOps CI/CD; runtime loaders verify signer, version, approval, and emergency revocation state independent of Search refresh, while APIM applies supported token/admission policies and MCP backends validate every tool input/output and resource permission.
- **Execution budgets & loop prevention:** Every A2A delegation propagates an absolute deadline, `max_depth`, call/token budget, `operation_id` idempotency key, and visited-capability list, with per-domain concurrency caps and circuit breakers.
- **Untrusted external agent defense:** Payloads arriving from third-party citizen/business AI agents are treated as untrusted input—subject to strict schema validation, indirect prompt-injection filtering, separate admission/rate-limit pools, and out-of-band human confirmation (e.g., BC Services Card step-up) before any Zone 2 state-changing action.
- **Independent graceful degradation:** If the LLM orchestrator **or** Azure AI Search fails or rate-limits, the Front Door falls back to a **signed, static/cached last-known-good directory** of authoritative BC.Gov service links and human contact routes.
- **Human-in-the-loop (HITL) & escalation SLAs:** State-changing/write actions require explicit citizen confirmation and policy-defined human approval gates, and human escalation queues define named receiving teams, operating hours, acknowledgement SLAs, and dead-letter handling.

## Request lifecycle

1. Receive a citizen goal and display appropriate notice/consent.
2. Classify broad intent without collecting unnecessary personal information.
3. Filter registry candidates by trust boundary, approval, jurisdiction, channel, language, and health.
4. Rank eligible candidates semantically.
5. Ask a clarifying question or offer a short choice if confidence is insufficient.
6. Load selected capability instructions.
7. Create a typed handoff envelope.
8. Delegate to a domain/specialist capability.
9. Load only necessary references and tools.
10. Execute, validate, record provenance, and return a coherent result.
11. Escalate or safely stop on uncertainty, policy boundary, system failure, or citizen request.

## Non-goals for the initial MVP

- Replacing all government channels.
- Giving one agent access to all systems and data.
- Selecting ministries or service areas solely because they appeared as examples in an early diagram.
- Treating guided form completion, advice, validation, submission, and system-of-record mutation as one undifferentiated capability.
- Training a bespoke model for every service before validating simpler grounding/agent patterns.
- Full autonomous resolution of high-impact or discretionary decisions.
- Treating Agent 365 inventory as a substitute for runtime semantic capability discovery.

## Production admission and responsibilities

The provincial service owner owns the routing contract and cross-domain experience; each ministry owns its rules, data authority, disclaimer and staffed escalation path. Named owners and approvals remain outstanding. Zone 1 is anonymous public guidance with no personal-record authority; Zone 2 requires proven citizen delegation and action confirmation; Zone 3 uses isolated workforce resources and approval roles. [Business obligations](architecture/business-architecture.md#service-accountability-and-release-boundaries-2026-11-24).

All ACA target runtimes use a private CAE behind the approved AFD/WAF, regional Application Gateway where required, and APIM ingress chain, with authenticated backend calls, verified TLS, least-privilege Entra identities, fail-closed Key Vault secrets, passwordless PostgreSQL where used, digest-pinned private ACR images and SHA-pinned OIDC delivery. Public endpoints must not provide a direct route to APIM or ACA. The shared AI Services Hub remains the model gateway; its regional processing and private routing must be confirmed before real citizen input. A working chat-completion call does not establish Foundry hosting or Responses compatibility. [Technology controls](architecture/technology-architecture.md#5-production-topology-and-identity-enforcement-2026-11-24).

MAF `core/clients/hosts` separation, rule-first gates, strict Pydantic contracts and bounded A2A/MCP execution apply to every host. Reading a verified skill does not authorize running its scripts. Unavailable AI falls back to reviewed deterministic guidance and never invents a compliance pass. Runtime registry authority, privacy-preserving audit and Agent 365 exports remain separate responsibilities. [Application controls](architecture/application-architecture.md#4-mandatory-maf-runtime-boundaries), [data controls](architecture/data-architecture.md#6-authority-publication-and-governance-synchronization).

The YAML examples and Justice POCs remain migration inputs. Publication requires schema, endpoint, identity and approval evidence under [contracts-v0](architecture/contracts-v0.md#9-existing-yaml-publication-compatibility). No architecture amendment closes the implementation security findings by itself.
