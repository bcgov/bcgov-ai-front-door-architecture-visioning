# Open questions and research backlog

## Decisions needed for the first architecture review

- Confirm the three MVP domains: research recommends **Courts / Small Claims**, **Housing / Residential Tenancy**, and **Benefits / Income Assistance** (anchoring Courts and proving deterministic rules + Zone 2 escalation).
- Is the MVP informational, transactional, or a deliberate mix (recommended: Zone 1 public read-only first, then authenticated pilot)?
- What is the smallest end-to-end citizen outcome that proves routing, delegation, action, evidence, and human escalation?
- Who owns the BC.Gov Front Door product, runtime registry contract, and cross-government service standards?

## Microsoft/platform architecture review questions

- **Agent 365 data residency & Canadian sovereignty:** Foundry resources can reside in Canada Central, but Microsoft Learn notes Agent 365 inventory, analytics, and governance telemetry follow the Entra tenant's storage location. Which exact telemetry fields leave Foundry for Agent 365, and can zero citizen prompt/response payloads be guaranteed to stay in Canada?
- **Agent 365 licensing for public-facing Azure agents:** Agent 365 is licensed per user in Commercial M365 plans. What is the licensing model for governing autonomous/public-facing Foundry agents serving anonymous citizens without M365 user licenses?
- **Entra Agent ID + Entra External ID (BCSC OIDC) OBO flow:** Does Entra Agent ID natively support On-Behalf-Of (OBO) token exchange when the upstream citizen identity is federated from BC Services Card via Entra External ID rather than an internal workforce Entra ID account?
- **Foundry Toolboxes vs. Azure API Management:** Both Foundry Toolboxes and APIM expose managed MCP endpoints. What is Microsoft's recommended boundary—should APIM sit behind Foundry Toolboxes, or should agents call APIM directly?
- **Defender real-time blocking for Foundry Hosted Agents (applies only if Foundry hosting is adopted; the tested baseline is MAF on ACA):** What is the exact parity of real-time runtime threat blocking (not just post-hoc alerting) for custom Foundry Hosted Agents serving public web traffic compared to Copilot Studio's M365 connector?
- **Foundry private-network compatibility & Canada East DR capacity:** Which exact combinations of Foundry Hosted Agents, memory snapshots, A2A endpoints, Prompt Agent tools, Regional-only Model Router, Prompt Shields, Groundedness, Task Adherence, and PTU are supported together over BYO VNet/Private Endpoints in Canada Central and Canada East? *(Partially tested in [Nov 2026 ALZ experiment](research/alz-ai-hub-experiment-2026-11.md); requires post-2026-06-25 `AIServices` project for private ACR, `/27`+ `Microsoft.App/environments` delegated subnet, and Standard BYO setup.)*
- **BC Gov AI Services Hub Agent Service vs. ALZ Policy Exemption (`WP-01A`):** Management-group policy `Deny deployment of selected Azure AI Services` currently blocks team-owned Foundry projects in ALZ subscriptions, while the shared AI Services Hub has `ai_agent.enabled = false` and exposes no `api/projects` route. Will the Hub enable Foundry Agent Service for tenants, or will Front Door require a policy exemption (or stay on ACA Plan B)?
- **AI Services Hub APIM PII Redaction & Private Route (`WP-01A`):** Per-tenant Hub PII redaction (`pii-anonymization.xml`) rewrites `input` to `messages`, breaking `/openai/v1/responses` (`HTTP 400`) and masking intake names/addresses; public gateway calls from ALZ egress hit App Gateway WAF `403`, while private APIM (`privatelink`) returns `200`. Confirm supported private APIM routing across spoke subnets and whether PII redaction can be scoped/disabled for Responses API workloads.
- **AI Services Hub `GlobalStandard` Model Residency (`WP-01A`):** Observed Hub tenant deployments are `GlobalStandard` (Canada East hub, potentially global inference). Can Canada-resident (`Standard`) deployments be provisioned to satisfy FOIPPA s.30.1 before Zone 1/Zone 2 production pilots?
- **Microsoft Decision 1.1 Availability in AI Services Hub (`WP-01A`):** Announced GA at Microsoft Ignite Nov 2026 (`https://commandline.microsoft.com/microsoft-decision-model-ga/`, `https://commandline.microsoft.com/microsoft-decision-1-model-foundry/`, `https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/introducing-microsoft-decision-1-1-build-faster-more-efficient-ai-applications-w/4573877`). Azure queries show it listed, but tenants cannot yet invoke it through the AI Services Hub. Can the Hub team enable Decision 1.1 in Canada Central/East, and how well does it fit two high-value classification roles: (1) **inside hybrid specialist agents** (e.g., Small Claims) to classify and route prompts to **deterministic code/tools, an LLM, or human escalation**, and (2) **at the BC.Gov Front Door** to classify citizen intent and route to federated domain agents (or direct human escalation) at low latency/cost?
- **Completed Deep-Dive Research (`research/`, Nov 2026):** Initial research completed for (1) [Microsoft Agent Framework (MAF)](research/microsoft-agent-framework-maf.md), (2) [Foundry Hosted Agents](research/foundry-hosted-agents-deep-dive.md), and (3) [Microsoft Decision 1.1](research/microsoft-decision-1-1-routing.md); remaining platform/Hub confirmations are tracked in `WP-01A` ([wp-01a-alz-ai-hub-enablement.md](work-packages/wp-01a-alz-ai-hub-enablement.md)).
- **Azure Front Door edge PoP residency:** Because Azure Front Door terminates TLS at global edge PoPs (potentially outside Canada, e.g., Seattle) and WAF logs may inspect request headers/bodies, what log-scrubbing, FOIPPA s.30.1 edge-termination approvals, and Canadian-only ingress fallback (e.g., Application Gateway for Zone 2) are required?
- How Agent 365 inventory identifiers map to runtime capability identifiers (deferred to `WP-06`).

## Registry and protocol design

- Aligning `contracts/*.yaml` examples to `contracts-v0.md` and reconciling capability ID namespaces.
- Health, approval, version, rollback, deprecation, and incident states.
- Contract compatibility with MCP, A2A, OpenAPI, and existing service catalogues.
- How a human service advertises availability and handoff expectations.

## Privacy, legal, security, and records

- **FOIPPA s.30.1 & data residency:** Does FOIPPA permit Agent 365 governance metadata/telemetry to reside outside Canada if the Entra tenant's default geography is non-Canadian, or does it require a MISA Data Processing Agreement (DPA), privacy notice disclosure, and ministerial approval?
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

- French and other language requirements.
- Accessibility and plain-language design.
- Alternatives for people with low digital access or confidence.
- Design for citizens dealing with multiple programs or small debts across agencies.
- Citizen ability to choose a person, inspect routing, correct facts, and appeal outcomes.
