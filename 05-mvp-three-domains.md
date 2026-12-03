# Secure federated capability MVP

> **Status:** Working architecture-proof plan, not approved service scope. Small Claims is the only evidence-backed starting point. Housing / Residential Tenancy and Benefits / Income Assistance are historical examples proposed during architecture ideation; they are not the result of comparative research or service-owner selection.

## Purpose

Demonstrate a secure, scalable, incrementally expandable AI-assisted service platform—not merely one more knowledge agent. The MVP should prove **capability discovery, federated routing, progressive disclosure, MCP tool governance, AI-assisted form completion, scoped deterministic action, public-to-private ingress, and human escalation**.

## Domain candidates and selection evidence

- **Courts / Small Claims (evidence-backed seed):** the Small Claims agent demonstrated the original specialist pattern and includes a clear deterministic boundary check (CRT <= $5,000 vs. Small Claims $5,001–$35,000). Prototype results and reusable assets still need to be inventoried and verified.
- **Housing / Residential Tenancy (illustrative candidate):** useful as an example of cross-domain routing and deterministic rules, but citizen volume, owner readiness, source quality, outcomes, and escalation capacity have not been researched or approved.
- **Benefits / Income Assistance (illustrative candidate):** useful as an example of sensitive-topic escalation and a possible Zone 2 boundary, but it has not been comparatively assessed against other candidate services and must not be treated as selected MVP scope.

Candidate selection requires documented evidence against all of these criteria:

1. clear citizen value and sufficient interaction volume;
2. an accountable service owner and available SMEs;
3. authoritative, maintainable source content;
4. a bounded form or workflow that combines authoritative knowledge, field guidance, validation and evidence;
5. at least two materially different invocation paths, for example `authoritative_content`, `deterministic_api`, `a2a_v1`, Streamable HTTP `/mcp`, `web_form_redirect`, or `human_service`;
6. a usable human escalation route;
7. privacy/security complexity appropriate for the experiment;
8. enough domain variation to prove federation rather than duplicate the same use case; and
9. a measurable basis for testing discovery precision, policy enforcement, latency, load, failure, onboarding and revocation.

The architecture review should record the candidate evidence, accountable decision maker, selected capabilities, and reason for excluding alternatives. The number of service areas is an explicit decision: prove the pattern with the smallest set that demonstrates federation across the required capability types.

## Suggested scope stages

### Stage 0 — Architecture, contracts, and 3-day compatibility spike

- Freeze `architecture/contracts-v0.md` (manifest schema, unified A2A execution envelope, result taxonomy, in-process skill signature/revocation contract) and pre-provision `/24` subnets and firewall egress approvals **before day 1**.
- Run a **3-day private-network compatibility spike** in the Zone 1 spoke (Canada Central): 1 Front Door agent (Python/MAF on **ACA Plan B in spoke, the proven baseline**; a Foundry Hosted Agent only if `WP-01A` clears), Small Claims plus the minimum number of additional **evidence-selected candidate specialists**, Git → asymmetrically signed Blob bundle → 1 Zone 1 Azure AI Search service + domain indexes + signed revocation list, and 1 spoke APIM instance wrapping mocked Azure Functions MCP servers (`estimate_filing_fee` plus a tool for the selected comparison domain), testing go/no-go questions `Q1–Q6` on a 50–80 utterance smoke set.
- Build the 200+ golden-utterance evaluation set in a **parallel SME track** (including ambiguous jurisdiction, stale references, injection, and unauthorized tool attempts), measuring **routing coverage alongside precision** (>95% precision, structural 0 unauthorized tool calls) before production pilot.

### Stage 1 — Responsible production pilot (Zone 1 public read-only first)

- Anonymous front door using public authoritative BC.Gov web/PDF RAG pipelines only, capped at **2 LLM hops** (intermediate domain front doors are rule/registry nodes), plus an independent static fallback site in both Canadian regions (Storage static website behind AFD origin-group failover).
- Discover and compare content, form, deterministic workflow, agent, MCP tool and human-service capabilities from versioned manifests. The model proposes a route; authorization, trust-zone policy, publication state and revocation gates determine whether it is eligible.
- Provide AI-assisted field guidance, source-grounded examples, validation and draft generation without submitting citizen records. A citizen remains in control of copy/paste or download, and a deterministic service validates the resulting artifact or action request.
- Start with **Small Claims** for public guidance/form/fee assistance and add only evidence-selected comparison services. Do not treat Residential Tenancy or Income Assistance as approved pilot scope until their owners, content, volume, human route, and risk suitability are documented.
- Real spoke APIM MCP gateways (plus read-only public MCP endpoint + signed static agent-card JSON for external AI agents), asymmetric Key Vault signing + emergency kill-switch revocation (`<= 60s`), **one Zone 1 Entra Agent Identity Blueprint with distinct least-privilege domain `AgentIdentity` registrations**, Defender for Cloud AI threat protection, and W3C OpenTelemetry tracing. (Defer Cosmos registry, Agent 365 sync, inline Groundedness, and Canada East agent DR to Stage 2+.)

### Stage 2 — One governed deterministic task and form path per selected service

- Add one deterministic workflow or governed MCP/API capability and one form-assistance/evidence path per selected service.
- Separate generating or prefilling a form from submitting it. Submission or system-of-record changes require a separately authorized, auditable capability.
- Require explicit confirmation before any external/state-changing action.
- Return evidence of completion or a precise failure/escalation state.

### Stage 3 — Authenticated pilot (Zone 2)

- Add one citizen-specific service via BC Services Card (OIDC) + Entra External ID (OBO mode) after privacy (PIA), security (STRA), records, and legal approval.
- Use a typed, minimized handoff and full audit trail.

## Demonstration scenario

1. Citizen says: “I received papers saying someone is suing me for $18,000. What do I do?”
2. BC.Gov Front Door recognizes a court/legal-service intent and delegates to Courts.
3. Courts identifies Provincial Court Small Claims and loads the Small Claims capability instructions.
4. The specialist loads the responding-to-a-claim reference and only the required forms/rules tools.
5. It explains the process, confirms jurisdiction and dates without giving legal advice, helps with the permitted next step, and offers human escalation.

## Exit criteria

- The selected domains and the evidence for selection are recorded and approved by accountable service owners.
- High-confidence routing on agreed benchmark scenarios.
- Safe clarification or escalation when confidence is low.
- No unauthorized capability appears as an eligible candidate.
- Source provenance is visible and stale content is detected.
- Discovery returns eligible content, agent, form, deterministic API/workflow, MCP tool and human-service routes where applicable; ineligible or revoked capabilities never appear as invocable.
- The same capability model can onboard, update, disable and revoke a service without changing the Front Door prompt or redeploying unrelated domains.
- Tool access is least-privilege and independently authorized.
- AFD/Application Gateway/APIM/private-workload paths are proven with measured probes, rate/load, no direct bypass, backend authentication and controlled failure.
- Typed handoffs meet minimization and audit requirements.
- Human handoffs include a useful summary and do not force citizens to start over.
- Service owners agree the result improves—not merely deflects—the interaction.

## Hardening gate amendment (2026-11-24)

Stage transitions also require [ADR-016–018](adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity) and [Q7–Q13](04-open-questions.md#2026-11-24-hardening-decisions-and-release-evidence). Stage 0 remains synthetic-only; Stage 1 never inherits the POC's authentication, TLS or residency gaps. Stage 2 Zone 1 tasks are public, read-only/deterministic; citizen-record writes wait for Stage 3 identity/approval evidence. No automatic Foundry migration or Agent 365 export is implied.
