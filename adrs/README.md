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

## ADR-016: Production admission is separate from POC connectivity

**Status:** Proposed — 2026-11-24. Amends ADR-005, ADR-009 and ADR-014; earlier records retain their rationale.

**Decision:** Adopt private ACA + MAF as the immediate engineering baseline, with explicit production admission gates for gateway/backend authentication, verified TLS, Canadian model processing, secret failure, input bounds, privacy and artifact provenance. Maintain separate deployment, workload and logical agent identities. Entra Agent ID must be proven with actual tenant claims and supported credentials; Zone 2 delegation stays gated by ADR-015. A public anonymous user reaches only the approved edge service, never an unauthenticated public CAE backend.

**Evidence:** [Justice review index](../../JAG-CSO-Assistant/docs/reviews/security-index.md) identifies public form-builder exposure, unauthenticated private APIs, insecure proxies, fail-open evaluation and telemetry gaps. The [November experiment](../research/alz-ai-hub-experiment-2026-11.md) demonstrates synthetic TEST connectivity, not closure of those findings. [Technology architecture](../architecture/technology-architecture.md#5-production-topology-and-identity-enforcement-2026-11-24) links the Microsoft evidence.

**Alternatives rejected:** Treating private IP reachability as authorization; exposing public data endpoints to bypass policy; treating an ACA health response as production assurance. Foundry remains an optional host after compatibility evidence, not an automatic remediation.

**Consequences:** `WP-01A`/`WP-02` carry topology/identity evidence; `WP-03` requires review findings closed or explicitly accepted by the accountable authority. App remediation is separate work; this documentation does not implement it.

## ADR-017: Deterministic enforcement, bounded execution and explicit approvals

**Status:** Proposed — 2026-11-24. Amends ADR-006, ADR-010, ADR-011 and ADR-014.

**Decision:** Require the same deterministic rule gate on every enabled host, strict typed input/output validation and aggregate budgets. A classifier may rank eligible options but cannot replace a security/statutory gate. Separate read-only skill loading from script execution approval; prohibit blanket auto-approval. Invalid/unavailable AI evidence never becomes a successful compliance check.

**Rationale:** MAF supplies workflow and approval mechanisms; business constraints, cross-host parity, tool/resource authorization and failure mapping remain application responsibilities. Structured model output alone proves neither correctness nor authorization.

**Alternatives rejected:** Prompt-only boundaries; model correction of authorization results; independent retry loops at every layer; blanket skill approvals; treating provincial orchestration outcomes as Justice compliance status codes.

**Consequences:** [Contracts v0 §§7–9](../architecture/contracts-v0.md#7-bounded-request-and-execution-profile) define proposed bounds and legacy-contract migration. Negative tests must cover bad identity, oversize input, stale skill, duplicate write, expired approval and malformed model results before publishing a capability.

## ADR-018: Minimized data contracts and asynchronous governance

**Status:** Proposed — 2026-11-24. Amends ADR-002, ADR-008 and ADR-012.

**Decision:** Keep AI Search as a rebuildable runtime discovery projection, signed release/control state as execution authority, and Cosmos DB for Stage 2 operational state. Agent 365 synchronization is asynchronous, metadata-allowlisted and separately approved; it is never a runtime lookup dependency. Enforce minimization/redaction before truncation/embedding and keep audit/FinOps signals body-free.

**Rationale:** Anonymous requests can contain personal information; a Canadian workload location does not prove model or governance residency. FOIPPA section 30.1 is repealed. Canadian processing remains the target design constraint while privacy/legal owners determine applicable authority, assessment and records requirements. [Business privacy interpretation](../architecture/business-architecture.md#privacy-and-residency-interpretation), [data controls](../architecture/data-architecture.md#6-authority-publication-and-governance-synchronization).

**Alternatives rejected:** Agent 365 as synchronous capability registry; transcript-based billing analytics; blanket Hub redaction disablement; treating pseudonyms or redaction as anonymous data; inferring production approval from manifest flags.

**Consequences:** Approved retention, deletion/restore tests, field-level export review and publish-time contract validation become release gates. Signed local revocation continues during a governance outage; unavailable/stale revocation fails closed.

## ADR-019: Federated publisher trust and authoritative Agent Cards

**Status:** Proposed — 2026-11-24. Amends ADR-002/012. **Owner:** Provincial contract owner with platform security (named assignees pending). **Target review date:** 2026-12-08, before WP-01 contract freeze.

**Context:** SVR-01 exposes an undefined trust relationship between central signing and recursive domain registries.

**Decision:** A centrally controlled offline/root trust anchor delegates separate HSM-backed publisher keys to each domain. A signed delegation binds the key ID, exact namespace prefix, explicit allowed zone set, capability kinds, validity interval and maximum delegation depth (zero onward delegation initially). Zones are separate authorities, not an ordinal clearance ladder: permission for Zone 3 never implies permission for Zone 1 or 2. The central publisher verifies the chain, scope, artifact digest, expiry and revocation before signing/admitting a release. Runtime consumers verify the admitted release in process. Delegation and admission never replace service-owner approval.

The registry-signed Agent Card and its digest are authoritative. App-served cards are informational projections that must match that digest; mismatch excludes the endpoint. Record publication, supersession and revocation in an append-only transparency log with no citizen content. Key compromise revokes the delegation and every dependent release; monotonic revocation sequence prevents rollback across regions.

**Alternatives rejected:** Unrestricted domain keys; a shared HMAC secret; trusting a live card solely because TLS succeeds; granting all zones from a maximum numeric zone.

**Consequences and acceptance:** WP-01 owns delegation/card schemas and negative namespace/zone/expiry fixtures. WP-02 proves cross-domain forgery rejection, card mismatch rejection and key-compromise propagation within 60 seconds. Q14 remains open until evidence is reviewed. Search remains a projection; Agent 365 remains asynchronous governance.

## ADR-020: Domain-issued attestations are separate signed artifacts

**Status:** Proposed — 2026-11-24. **Owner:** Justice domain security and CSO system owner (named assignees pending). **Target review date:** 2026-12-08, before WP-05 contract acceptance.

**Context:** SVR-03 and NEW-04 identify a symmetric PD-72 token without audience, subject or rule-coverage binding.

**Decision:** Adopt a versioned asymmetric JWS ES256 profile, with an HSM-backed issuer key distinct from registry publishing keys, a protected `kid`, an algorithm allowlist and pinned issuer/JWKS trust. Mandatory claims are `iss`, `aud`, opaque `sub`, `iat`, `exp`, `jti`, `doc_sha256`, `rule_set`, `rule_version`, `evaluated[]`, `skipped[]` and the domain status. Verifiers require the expected document hash, issuer, audience and authenticated subject/matter binding; they check expiry and revocation before acceptance. Coverage sets must be unique, disjoint and complete against the versioned rule set. No successful attestation is issued while a mandatory rule is `SKIPPED` or a blocking rule is `HARD_STOP`.

Justice statuses remain exactly `PASS`, `SOFT_WARNING`, `HARD_STOP`, `SKIPPED`; this profile neither grants filing authority nor adds a status. Define approved SOFT_WARNING filing behavior with the CSO owner. No names, document text or raw court file numbers enter claims or telemetry.

**Alternatives rejected:** Shared issuer/verifier HMAC; optional document hash; treating an orchestration `completed` outcome as compliance success.

**Consequences and acceptance:** WP-01 publishes the schema and WP-05/P2-07 implement consumer interoperability. Q15 must specify maximum lifetime, rotation overlap, revocation availability, consumer ownership and v1 retirement date. A bounded dual-verification migration requires explicit consumer approval; never silently fall back to v1 after a v2 failure. Tamper, wrong-subject/hash/audience, expiry, replay and revoked-key fixtures must fail. Until then v1 is restricted to synthetic TEST and is not a production attestation.

## ADR-021: Ministry zone isolation and private employee channels

**Status:** Proposed — 2026-11-24. Amends ADR-004/009. **Owner:** Platform network owner and ministry security, with Power Platform administrator (named assignees pending). **Target review date:** 2026-12-08, before WP-02 topology acceptance.

**Context:** SVR-04/05 identify mixed-zone Project Sets and no demonstrated private path for low-code employee channels.

**Decision:** Default to a separate Project Set/subscription and platform-provisioned spoke per zone. Co-hosting is an exception requiring documented platform/security approval before deployment: separate CAEs, delegated subnets and deny-by-default NSGs, Key Vaults, storage/database/Search resources, workload identities and zone blueprints, APIM instances/products, and scoped log access. Product labels alone provide no isolation. Prove denied east-west paths, control-plane role separation and data-access denial across zones. Record residual subscription-admin blast radius and approved IP budget in the registry; insufficient address space blocks co-hosting rather than weakening controls.

Power Apps/Copilot Studio remain Zone 3 only. Enable a channel only after Q16 proves a supported private Power Platform VNet or gateway path to private APIM, Entra OAuth user delegation, environment DLP and backend author/reviewer/publisher separation. Tenant, region, licensing and network support are Unknown. Until proved, disable these connector channels and use the approved private workforce web path; never expose the backend publicly as a workaround.

**Alternatives rejected:** Shared CAE plus zone labels; public unauthenticated connector endpoints; API-key-only workforce authorization.

**Consequences and acceptance:** WP-02 records isolation matrices and Q16 tests; P2-09 consumes the accepted pattern. All apps retain backend authorization independently of network placement. A POC Project Set is not grandfathered into production.

## ADR-022: Policy decisions have explicit owners and durable evidence

**Status:** Proposed — 2026-11-24. Amends ADR-011/017. **Owner:** Provincial contract owner and domain security leads (named assignees pending). **Target review date:** 2026-12-08, before WP-02 policy tests.

**Context:** SVR-14 leaves per-tool authorization, budgets and approval state assigned to an unspecified policy service.

**Decision:** Stage 1 Zone 1 read-only policy decisions are domain-owned, deterministic components implementing the common contracts-v0 policy interface. APIM is the gateway enforcement point; the backend rechecks object/action authority. Before Zone 2 writes, the provincial platform team must operate a shared, audited decision/approval service and durable decision log, with domain owners supplying versioned resource policies. This is a planned component, not an existing Azure service claim.

A decision binds principal, zone, citizen/purpose when applicable, capability/policy version, action digest, resource, operation ID, expiry and budget reservation. Approval consumption and idempotency are atomic across replicas. Decision logs contain opaque identifiers and reason codes, never bodies or tokens. An unavailable policy service, stale decision, replay or exhausted budget denies the operation; it does not reuse a prior allow for another action. Zone 3 publishing also requires durable approval state and separation of duties.

**Alternatives rejected:** APIM token validation as complete object authorization; model-driven permission checks; process-local approvals; a mandatory central network hop for every anonymous static read.

**Consequences and acceptance:** WP-01 specifies the interface; WP-02 tests fail-closed and cross-principal denial; WP-04 proves tools; WP-05 proves atomic approval/idempotency and log recovery before transactions. Service owner, RTO/RPO, capacity and on-call assignment are WP-05 entry requirements.
