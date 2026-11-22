# Architecture decision record

Statuses are **working hypothesis**, **proposed**, or **accepted for MVP**. Nothing in this workbench represents enterprise approval.

## ADR-001: Use “capability” as the discovery unit

**Status:** Working hypothesis

**Decision:** Register agents, APIs, workflows, authoritative content, forms/processes, and human services through a common capability contract.

**Rationale:** The front door should route to the best reliable outcome, not force every service to become an agent.

**Consequences:** Manifests need a `kind`, invocation contract, ownership, availability, and escalation metadata.

## ADR-002: Centralized governance, federated discovery

**Status:** Working hypothesis

**Decision:** Use enterprise-wide governance and inventory while allowing domains to own runtime registries and capability routing within their boundaries.

**Rationale:** A BC-wide router should not carry every leaf capability. Domains should evolve independently while meeting common contracts.

**Consequences:** Stable identifiers, registry federation, conformance tests, and shared policy schemas are required.

## ADR-003: Progressive disclosure at every level

**Status:** Working hypothesis

**Decision:** Index compact manifests first; load capability instructions, references, and tools only after routing narrows.

**Rationale:** This scales context, reduces accidental exposure, and mirrors the lean `SKILL.md → references → tools` pattern.

**Consequences:** Every link must be explicit; manifests remain declarative; detailed behavior stays in governed instructions/runtimes.

## ADR-004: Separate discovery from authorization

**Status:** Proposed

**Decision:** Registry discovery never grants access. Candidate filtering and invocation are independently authorized.

**Rationale:** Semantic relevance is not a security decision.

**Consequences:** The router receives only policy-eligible candidates and passes verified identity/consent state in the handoff envelope.

## ADR-005: Enforce trust boundaries outside prompts

**Status:** Proposed (updated with Entra Agent ID & isolation guidance)

**Decision:** Public (Zone 1), authenticated-citizen (Zone 2), and employee/internal (Zone 3) capabilities and data are separated across identity, data, compute, network, and capacity planes using **one Entra Agent Identity Blueprint per trust boundary** (with distinct least-privilege `AgentIdentity` registrations per domain—authorized by exact `oid`, never Blueprint-wide), **separate Azure AI Search services, Key Vaults, Storage accounts, Cosmos DB accounts, and Spoke APIMs per trust zone** (with Zone 3 in a dedicated Subscription/VNet). Within Zone 1, start with one shared Search service and separate domain indexes, splitting by domain when SLOs require.

**Rationale:** A label in a prompt is not an access-control boundary, and sharing a single Search service or broad managed identity across trust zones risks cross-zone leakage or noisy-neighbor starvation. Within Zone 1, starting with one shared Search service and separate domain indexes controls cost; domains split to dedicated Search services when volume, sensitivity, or availability SLOs justify it.

**Consequences:** Cross-boundary flows require explicit approved gateways, sanitization, OBO/token re-evaluation, and audit.

## ADR-006: Use typed handoffs

**Status:** Proposed

**Decision:** Delegate structured fields—intent, summary, citizen-supplied facts, provenance, identity assurance, consent, constraints, and correlation ID—rather than copying the entire transcript by default.

**Rationale:** Typed handoffs improve minimization, interoperability, testing, and auditability.

**Consequences:** A versioned envelope schema and redaction rules are required.

## ADR-007: Keep humans in the service system

**Status:** Proposed

**Decision:** Every capability declares escalation conditions and a usable human route.

**Rationale:** Complex, sensitive, novel, or high-impact interactions require judgement and accountability. Human feedback also supports continuous improvement.

**Consequences:** MVP measures escalation quality and handoff completeness, not only automation rate.

## ADR-008: Treat Microsoft Agent 365 as a governance/control-plane capability

**Status:** Proposed (confirmed by Microsoft guidance; data residency & licensing open for review)

**Decision:** Use **Microsoft Agent 365** strictly as the **enterprise governance, inventory, and security control plane**, never as the low-latency runtime semantic capability registry for the public BC.Gov Front Door.

**Rationale:** Agent 365 is designed for IT/security administrators to inventory agents, assign owners, review Defender/Purview risk signals, and track Copilot Credits. Runtime discovery will be served by a dedicated **Azure AI Search + Cosmos DB** registry, with CI/CD pipelines synchronizing published agent metadata and Entra Agent IDs into Agent 365.

**Consequences:** Define a synchronization/mapping pattern between the BC.Gov capability registry and Agent 365, and validate FOIPPA data residency for Agent 365 telemetry.

## ADR-009: Standardize public-facing agents on Microsoft Foundry Agent Service

**Status:** Proposed. **Amended 2026-11-22:** the standard is now **MAF 1.0 as the agent framework, hosted on ACA Plan B (proven in the TEST ALZ via `small-claims-agent-app`, `WP-01B`)**; Foundry Agent Service remains the preferred option for stateful specialists and Prompt Agents but is gated by `WP-01A` (shared Hub `ai_agent.enabled=false`; policy blocks team-owned Foundry projects). The original decision text below is preserved for provenance.

**Decision:** Standardize the public-facing BC.Gov Front Door and federated domain/specialist agents (Zone 1 & Zone 2) on **Microsoft Foundry Agent Service** (Hosted + Prompt Agents). Restrict **Copilot Studio** to internal employee-facing M365/Teams agents (Zone 3).

**Rationale:** While Copilot Studio supports anonymous web chat and Generic OAuth 2, Foundry provides full architectural control over custom hybrid orchestration, A2A v1.0 federation, regional Azure data residency (e.g., Canada Central), APIM MCP governance, and granular Entra Agent ID trust boundaries.

**Consequences:** Ministries build public citizen agents on Foundry/A2A patterns while retaining Copilot Studio for internal M365 productivity agents.

## ADR-010: Hybrid routing over pure recursive LLM delegation

**Status:** Proposed

**Decision:** Use **deterministic rules + semantic shortlisting (Azure AI Search)** for initial routing, reserving LLM reasoning for ambiguous queries and specialist execution.

**Rationale:** Pure recursive LLM delegation (Front Door LLM → Domain LLM → Specialist LLM) compounds latency, token cost, and stochastic misrouting. Deterministic rules also ensure hard legal boundaries (e.g., CRT <= $5,000 vs. Small Claims $5,001–$35,000) are enforced reliably.

**Consequences:** Capability manifests must include explicit `exclusions` and deterministic filter fields alongside semantic intent descriptions.

## ADR-011: Mandate Azure API Management for MCP and enforce A2A execution budgets

**Status:** Proposed

**Decision:** Mandate that **all** specialist-to-tool traffic traverses **Azure API Management (AI Gateway)** using Streamable HTTP (`/mcp`)—direct agent-to-backend connections and deprecated HTTP+SSE transport are prohibited. Keep **A2A v1.0** strictly for agent-to-agent delegation and **MCP** strictly for agent-to-tool/data integration, and enforce a **versioned execution contract** (absolute deadline, `task_id`, `correlation_id`, `operation_id` idempotency key, `max_depth`, call/token budgets, visited-capability IDs, and per-domain circuit breakers).

**Rationale:** APIM centralizes JWT/Entra Agent ID validation, rate limiting, JSON schema validation, tool allow-listing, and audit logging. A2A v1.0 alone does not prevent routing loops, retry storms, or duplicate writes; explicit execution budgets and circuit breakers bound cost and blast radius.

**Consequences:** All backend APIs and Azure Functions exposed to agents must be registered in APIM, and orchestrators must propagate deadlines, budgets, and W3C trace context across every hop.

## ADR-012: Asymmetric artifact signing, kill-switch revocation, and independent fallback

**Status:** Proposed

**Decision:** Sign capability manifests, `AGENT.md`, and `SKILL.md` release bundles with **asymmetric keys (ECDSA) protected by an isolated Security Key Vault HSM**, binding `{capability_id, version, trust_zone, sha256_digest, issued_at, expires_at}` inside the signature. Verify signatures **in-process** via pinned public keys and enforce a monotonic anti-rollback revocation list (`crl_seq`, `expires_at <= 60s`) on **every APIM `/mcp` (read/write) and `/a2a` invocation** (evicting active threads on revoked versions). Maintain an independent, **WORM-locked static fallback site** in both Canadian regions behind AFD Private Link (`<= 30s` failover).

**Rationale:** A raw SHA-256 hash can be forged if an attacker replaces both the artifact and its digest, and a Search-coupled fallback fails if Azure AI Search itself is unavailable.

**Consequences:** GitOps publishing pipelines must publish immutable signed release bundles, and Front Door edge/Web App layers must retain an independent static fallback route.

## ADR-013: First-class support for external citizen and business AI agents

**Status:** Proposed

**Decision:** Design the BC.Gov Front Door to serve both human channels and external AI agents acting on a citizen's or business's behalf (e.g., Grok, Muse, Duet, Autopilot) through **edge-APIM-governed two-tier ingress**—**Tier A** (anonymous cached/structured JSON + read-only public MCP + signed static `agent-card.json`) and **Tier B** (`mTLS` / `RFC 9421` verified platforms + A2A v1.0)—rather than web scraping.

**Rationale:** In an AI-native ecosystem, citizens will increasingly delegate government interactions to their own personal or enterprise agents. A governed machine-readable front door preserves authoritative provenance, enforces rate limits and trust boundaries, and supports verifiable delegated consent.

**Consequences:** Edge/APIM layers must distinguish legitimate external agents from abusive bots, enforce strict input/injection sanitization, and require out-of-band citizen confirmation for Zone 2 transactions.

## ADR-014: Cap LLM delegation at two hops and adopt ACA as Foundry Hosted Agent Plan B

**Status:** Proposed. **Update 2026-11-22:** Plan B is no longer only a fallback: a MAF 1.0 specialist (`small-claims-agent-app`) runs on ACA in the TEST ALZ and is the current baseline; Foundry Hosted Agents remain the optional, gated host.

**Decision:** Cap synchronous routing at **at most 2 LLM hops** (Front Door hybrid orchestrator → leaf specialist), making intermediate domain front doors deterministic rule/registry nodes. Name **Azure Container Apps (MAF container in spoke)** as the approved **Plan B** if Microsoft Foundry Hosted Agents lack BYO VNet, memory snapshots, A2A, or PTU parity in Canada Central during the Stage 0 spike.

**Rationale:** Multi-tier LLM chains compound p95 latency past 8–10 seconds and burn tokens, while untested Foundry preview/regional combinations cannot be allowed to stall the pilot.

**Consequences:** Domain routing uses compiled Level-1 Azure AI Search manifests + deterministic rules (`architecture/contracts-v0.md`), and MAF orchestration code remains portable between Foundry Hosted Agents and ACA.

## ADR-015: Zone 2 cross-tenant identity and transaction-token Plan B

**Status:** Proposed (pending Zone 2 identity spike)

**Decision:** Keep Zone 2 citizen authentication out of Stage 0/1 until a dedicated **2-day identity spike** validates cross-tenant token flow between **Entra External ID (BCSC OIDC)** and **Entra Agent ID** (workforce tenant). If native cross-tenant OBO is unsupported, adopt a **BC-owned RFC 8693 STS transaction token** (`<= 5 min`, sender-constrained `DPoP`/mTLS `cnf`, nested `act`, `sub`, `acr`, `consent_hash`) where APIM validates both the caller `AgentIdentity` `oid` and the citizen transaction token, paired with `RFC 9396` / BCSC CIBA confirmation bound to exact server-side action hashes.

**Rationale:** Entra OBO exchange does not natively cross tenants, and citizen credentials must never enter LLM prompts or general A2A payloads.

**Consequences:** Stage 3 authenticated pilots depend on completing the identity spike and implementing out-of-band citizen consent/confirmation (e.g., BCSC CIBA-style backchannel).
