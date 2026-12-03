# Open questions and research backlog

## Decisions needed for the first architecture review

- **Frame the MVP as a platform and operating-model proof, not a ministry-domain selection:** prove secure, scalable, federated discovery and execution across authoritative knowledge, form assistance, deterministic APIs/workflows, A2A specialists, MCP tools, and human service. Courts / Small Claims is one evidence-backed seed; Housing / Residential Tenancy and Benefits / Income Assistance are historical examples, **not researched or approved recommendations**.
- **Select the smallest representative capability set using evidence:** compare candidates by citizen need/volume, accountable owner and SMEs, authoritative content, bounded form/workflow, deterministic and AI-assisted steps, human escalation, measurable outcomes, privacy/security suitability, and whether the set demonstrates materially different discovery and execution paths. Record the evidence and decision; the historical three-domain diagram is not a portfolio ranking.
- **Define the interaction boundary:** begin with Zone 1 public read-only knowledge and prefilled/downloadable form assistance; prove a non-destructive deterministic action before any write to a system of record; keep authenticated citizen transactions, delegated authority, and personal-data writes gated to Zone 2 evidence. Generating a form, validating a field, checking a fee, or estimating a deadline is not the same as submitting it.
- What is the smallest end-to-end citizen outcome that proves discovery of content, agents, forms, MCP tools and human routes; deterministic and AI-assisted handoff; policy enforcement; evidence; failure handling; and human escalation?
- **Can the discovery and registry model scale incrementally?** Prove versioned capability onboarding, signed publication/revocation, semantic shortlisting, least-context loading, cache/registry partitioning, tenancy/isolation, and removal without redesigning a central prompt or redeploying every domain.
- **Can the public ingress and private workload chain meet BC Gov ALZ controls?** Prove AFD, regional Application Gateway WAF v2, APIM, Private Link/VNet, internal ACA/Foundry routing, WAF DRS 2.2, managed identity, no-direct-bypass enforcement, healthy probes/UDRs, DDoS/rate limits, and private backend dependencies under measured load and failure conditions.
- Who owns the BC.Gov Front Door product, runtime registry contract, and cross-government service standards?

## Microsoft/platform architecture review questions

- **Agent 365 data residency & Canadian sovereignty:** Foundry resources can reside in Canada Central, but Microsoft Learn notes Agent 365 inventory, analytics, and governance telemetry follow the Entra tenant's storage location. Which exact telemetry fields leave Foundry for Agent 365, and can zero citizen prompt/response payloads be guaranteed to stay in Canada?
- **Agent 365 licensing for public-facing Azure agents:** Agent 365 is licensed per user in Commercial M365 plans. What is the licensing model for governing autonomous/public-facing Foundry agents serving anonymous citizens without M365 user licenses?
- **Entra Agent ID + Entra External ID (BCSC OIDC) OBO flow:** Does Entra Agent ID natively support On-Behalf-Of (OBO) token exchange when the upstream citizen identity is federated from BC Services Card via Entra External ID rather than an internal workforce Entra ID account?
- **Foundry Toolboxes vs. Azure API Management:** Both Foundry Toolboxes and APIM expose managed MCP endpoints. What is Microsoft's recommended boundary—should APIM sit behind Foundry Toolboxes, or should agents call APIM directly?
- **Defender real-time blocking for Foundry Hosted Agents (applies only if Foundry hosting is adopted; the tested baseline is MAF on ACA):** What is the exact parity of real-time runtime threat blocking (not just post-hoc alerting) for custom Foundry Hosted Agents serving public web traffic compared to Copilot Studio's M365 connector?
- **Foundry private-network compatibility & Canada East DR capacity:** Which exact combinations of Foundry Hosted Agents, memory snapshots, A2A endpoints, Prompt Agent tools, Regional-only Model Router, Prompt Shields, Groundedness, Task Adherence, and PTU are supported together over BYO VNet/Private Endpoints in Canada Central and Canada East? *(Partially tested in [Nov 2026 ALZ experiment](research/alz-ai-hub-experiment-2026-11.md); requires post-2026-06-25 `AIServices` project for private ACR, `/27`+ `Microsoft.App/environments` delegated subnet, and Standard BYO setup.)*
- **BC Gov AI Services Hub Agent Service vs. ALZ Policy Exemption (`WP-01A`):** Management-group policy `Deny deployment of selected Azure AI Services` currently blocks team-owned Foundry projects in ALZ subscriptions, while the shared AI Services Hub has `ai_agent.enabled = false` and exposes no `api/projects` route. Will the Hub enable Foundry Agent Service for tenants, or will Front Door require a policy exemption (or stay on ACA Plan B)?
- **AI Services Hub APIM PII Redaction & Private Route (`WP-01A`):** Per-tenant Hub PII redaction (`pii-anonymization.xml`) rewrites `input` to `messages`, breaking `/openai/v1/responses` (`HTTP 400`) and masking intake names/addresses; public gateway calls from ALZ egress hit App Gateway WAF `403`, while private APIM (`privatelink`) returns `200`. Confirm supported private APIM routing across spoke subnets and how protocol-aware redaction can support Responses without disabling privacy controls.
- **AI Services Hub `GlobalStandard` Model Residency (`WP-01A`):** Observed Hub tenant deployments are `GlobalStandard` (Canada East hub, potentially global inference). Can approved Canadian-geography `Standard` or Regional Provisioned deployments be provisioned before Zone 1/Zone 2 production pilots? DataZone is not a Canada-pinning substitute.
- **Microsoft Decision 1.1 Availability in AI Services Hub (`WP-01A`):** Announced GA at Microsoft Ignite Nov 2026 (`https://commandline.microsoft.com/microsoft-decision-model-ga/`, `https://commandline.microsoft.com/microsoft-decision-1-model-foundry/`, `https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/introducing-microsoft-decision-1-1-build-faster-more-efficient-ai-applications-w/4573877`). Azure queries show it listed, but tenants cannot yet invoke it through the AI Services Hub. Can the Hub team enable Decision 1.1 in Canada Central/East, and how well does it fit two high-value classification roles: (1) **inside hybrid specialist agents** (e.g., Small Claims) to classify and route prompts to **deterministic code/tools, an LLM, or human escalation**, and (2) **at the BC.Gov Front Door** to classify citizen intent and route to federated domain agents (or direct human escalation) at low latency/cost?
- **Completed Deep-Dive Research (`research/`, Nov 2026):** Initial research completed for (1) [Microsoft Agent Framework (MAF)](research/microsoft-agent-framework-maf.md), (2) [Foundry Hosted Agents](research/foundry-hosted-agents-deep-dive.md), and (3) [Microsoft Decision 1.1](research/microsoft-decision-1-1-routing.md); remaining platform/Hub confirmations are tracked in `WP-01A` ([wp-01a-alz-ai-hub-enablement.md](work-packages/wp-01a-alz-ai-hub-enablement.md)).
- **Azure Front Door edge PoP residency & regional Application Gateway (`TECH-027`):** Because Azure Front Door terminates TLS at global edge PoPs (potentially outside Canada, e.g., Seattle) and WAF logs may inspect request headers/bodies, what log-scrubbing, privacy/landing-zone edge-termination approvals, and Canadian-only ingress fallback are required? Prove whether the approved topology is AFD → Application Gateway WAF v2 → APIM → private ACA, or whether a public Application Gateway is the regional ingress. For the public-IP option, obtain the Public Cloud service request for the custom UDR through Azure Firewall and prove healthy probes, direct-origin blocking, TLS/SNI, WebSocket/HTTP/2, DRS 2.2, request-body inspection, bot protection, and backend authentication. Use a private Application Gateway for internal-only paths.
- How Agent 365 inventory identifiers map to runtime capability identifiers (deferred to `WP-06`).

## Registry and protocol design

- **Outcome-based capability discovery:** What shared metadata and interaction model let citizens and the Front Door find authoritative content, deterministic processes/APIs, forms, agents, and human services by desired outcome without treating every route as an agent?
- **Shared document-processing platforms:** how do asynchronous, human-in-the-loop services (OCR/forms extraction with confidence gating) advertise themselves in the manifest (task/status contract, review route, input channels), and which data path may carry scanned citizen documents? Front Door should discover and hand off, not reimplement per-form handling. See [research/document-processing-platform-lessons.md](research/document-processing-platform-lessons.md). The platform's current identity is Keycloak plus API keys: decide whether Front Door reaches it through an APIM-fronted Entra bridge, and obtain residency evidence for the model deployment it uses.
- Aligning `contracts/*.yaml` examples to `contracts-v0.md` and reconciling capability ID namespaces.
- Health, approval, version, rollback, deprecation, and incident states.
- Contract compatibility with MCP, A2A, OpenAPI, and existing service catalogues.
- How a human service advertises availability and handoff expectations.

## Privacy, legal, security, and records

- **FOIPPA and data residency:** Section 30.1 is repealed (see the business view). What collection/disclosure authority, PIA, contractual safeguards and applicable government-policy approvals cover Agent 365 processing, including service-generated data replication?
- **STRA/PIA gates for AI processing:** Confirm Privacy Impact Assessment (PIA) and Security Threat and Risk Assessment (STRA) timing—any new cross-cloud AI flow or Protected B+ workload requires a STRA before TEST and a PIA before production.
- **Zero-retention & inadvertent PII:** What data-minimization and zero-retention configurations are required for Foundry model deployments in Canada Central/East when citizens inadvertently paste personal health or legal details into Zone 1 anonymous chat?
- **HITL legal attestation:** What level of human-in-the-loop (HITL) attestation is legally required before an agent can submit a court filing or benefits application on behalf of a citizen?
- **External AI agent delegation & edge controls:** How should BC.Gov authenticate, rate-limit, and distinguish legitimate citizen-authorized third-party agents (e.g., Grok, Muse, Duet, Autopilot) from abusive scrapers at Azure Front Door / APIM, and what delegated OAuth/OIDC consent flow governs Zone 2 access?
- **Third-party agent relay & liability:** What provenance, disclaimer, and audit requirements apply when an external AI agent summarizes or relays BC.Gov Front Door guidance back to a citizen?
- Privacy impact and authority for cross-program routing and data sharing (formal PIA/STRA and OCIO/Legal review).
- Consent and identity-assurance requirements (e.g., BCSC LoA 2/3) by task.
- Public-content provenance and update responsibilities.
- Legal-information versus legal-advice boundaries for Courts.
- Prompt injection, tool poisoning/confusion, impersonation, data exfiltration, and confused-deputy controls.
- Retention, records classification, audit access, and citizen transcript controls.
- Red-team design and independent assurance (indirect prompt injection against RAG and MCP responses).

## Quality and evaluation

- Ground-truth test sets owned by domain SMEs.
- Routing precision/recall and safe-clarification thresholds.
- Task completion, factual correctness, provenance, accessibility, equity, and escalation quality.
- Stochastic test methodology, reproducibility, change control, and regression gates.
- Operational monitoring for drift, stale content, system failure, and policy violations.
- Service-quality KPIs that avoid a race to the bottom on deflection or cost.

## Service design and inclusion

- **Agent-mediated publishing, brand and service design:** What evidence and governance should guide publishing authoritative content for direct human and agent consumption, maintaining recognizable government attribution through third-party assistants, evolving service-design skills, and measuring outcomes across channels? Treat agent experiences as an extension of accessible web and assisted service until accountable owners approve a change.
- French and other language requirements.
- Accessibility and plain-language design.
- Alternatives for people with low digital access or confidence.
- Design for citizens dealing with multiple programs or small debts across agencies.
- Citizen ability to choose a person, inspect routing, correct facts, and appeal outcomes.

## 2026-11-24 hardening decisions and release evidence

**Resolved in the target:** ACA stays the immediate host; Foundry remains gated. Rule enforcement precedes models on every host; skill reads and script execution have distinct approvals. Runtime registry and Agent 365 are separate planes. Private ingress requires workload/resource authorization. These are proposed architecture decisions in ADR-016–018, not closed implementation findings.

| Gate | Accountable role (named assignee required) | Evidence needed | Delivery gate |
|---|---|---|---|
| Q7 — private ingress / Tier B TLS | Platform network and API gateway owners | Exact SKU/region AFD or regional WAF → APIM → private ACA path; backend bypass denial; mTLS termination and RFC 9421 replay protection; no public CAE | WP-02 before WP-03/04 |
| Q8 — agent/citizen identity | Identity and domain security owners | Actual token issuer/audience/agent claims; blueprint permission inheritance; MI federation; cross-tenant citizen OBO or approved STS, action-bound confirmation | WP-02 for workload identity; WP-05 for Zone 2 |
| Q9 — data processing | Privacy officer and Hub owner | Canadian inference SKU/geography, retention/abuse monitoring, protocol-preserving redaction, edge and support processing; no Global/DataZone assumption | WP-01A before real citizen input |
| Q10 — runtime/schema parity | Provincial contract owner and domain engineers | Published schema + legacy mapping, unique expected rule results, negative host/tool tests, aggregate budgets/idempotency; correct A2A v1.0 card/methods | WP-01/01B/02 |
| Q11 — service accountability | Product owner, ministry owner, legal and records officers | Named approvers, collection authority/notice, disclaimer, retention/holds, human route staffing/acknowledgement and correction process | WP-03; transaction approvals at WP-05 |
| Q12 — supply chain and operations | Platform security and service operations | Private runner/state, SHA/digest pins, TLS/secret/DB negative tests, privacy canaries, measured load/failover and recovery objectives | WP-02/03 |
| Q13 — governance export | Agent 365 tenant admin and privacy officer | Inventory mapping, exact export fields/defaults, geography/replication, license coverage, retention and suspension propagation | WP-06; export off until approved |

The [changelog](architecture/architecture-hardening-changelog.md) records YAML syntax validation separately from release conformance. In particular, Justice manifests marked approved still reference POC endpoints and incomplete assurance/schema metadata; exclude them from production publication until reconciled. Do not close those issues based on a successful YAML parse.

## Stage 2 residual decisions and evidence — 2026-11-24

ADR-019–022 and the resilience/output profiles now record proposed decisions. They resolve design omissions for review; none of the following evidence gates is closed by writing them. Review target is 2026-12-08; named assignees are still required.

| Gate | Accountable role | Evidence and closure | Delivery gate |
|---|---|---|---|
| Q14 — delegated publisher trust | Provincial contract owner + platform security | Namespace/explicit-zone grant schema; central admission chain; authoritative-card digest; compromise drill and cross-namespace/zone rejection; transparency log | WP-01 design; WP-02 measured proof |
| Q15 — domain attestation consumers | Justice security + CSO owner | Accepted ADR-020 claims/coverage, subject/hash/audience checks, lifetime, HSM/JWKS support, replay/revocation and bounded v1 retirement; consumer interop report | WP-01 profile; WP-05 before binder admission |
| Q16 — Zone 3 channel and co-hosting | Network/security owners + Power Platform admin | Accepted ADR-021 Project Set isolation; tenant-supported private connector route, OAuth/DLP/role tests; otherwise disable low-code channels | WP-02 topology; P2-09 before channel enablement |

Amend existing evidence records rather than creating parallel answers:

- **Q5/Q8:** use one identity evidence record in WP-02; include all three zone blueprints, exact `oid` allowlists, credential inheritance and deployment/pull/runtime separation. Citizen delegation still closes only at WP-05.
- **Q7:** WP-02 proves private topology; WP-04 additionally fixes and tests Tier B signature validity/skew window, durable nonce-store TTL/atomic replay denial, key registration/rotation and per-`client_id` revocation. These values remain Unknown until the external-ingress owner approves the profile.
- **Q9:** include inference, embeddings, Document Intelligence, abuse monitoring/support and telemetry geography/retention; evidence for one model does not cover the others. Enforce a synthetic-only configuration until approved.
- **Q11:** name records owners and document legal-hold propagation to caches, indexes, Blob, backups/restores and provider stores; document exclusions and compensating controls where provider deletion/hold behavior is unavailable.
- **Q12:** include skill-script digest/provenance and constrained runner tests, private state locking/bootstrap, regional CRL failure, static retraction, secret rotation and detection exercises.
- **Q13:** remains gated and asynchronous; no governance approval substitutes for runtime release evidence.

Hub credential/header choice, workload quotas and managed-identity support (SVR-07) belong to WP-01A. Retention/TTL and recovery objectives (SVR-12) remain Unknown per store. Proposed secret rotation values in technology §8 require owner acceptance. No real-citizen gate is waived by a synthetic spike or a timebox ending.
