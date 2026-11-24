# Proposed three-domain MVP

## Purpose

Demonstrate that the pattern scales beyond a single agent while keeping risk and scope controlled. The MVP should prove **one front door, federated routing, progressive disclosure, scoped action, and human escalation**.

## Domain selection

- **Courts / Small Claims:** anchor domain because the Small Claims agent demonstrated the original pattern and includes a clear deterministic boundary check (CRT <= $5,000 vs. Small Claims $5,001–$35,000).
- **Housing / Residential Tenancy:** high citizen volume with clear deterministic rules on eviction notices, rent increases, and security deposits.
- **Benefits / Income Assistance:** demonstrates sensitive-topic escalation, eligibility triage, and the Zone 2 authenticated citizen boundary.

Selection criteria:

1. clear citizen value and sufficient interaction volume;
2. an accountable service owner and available SMEs;
3. authoritative, maintainable source content;
4. a bounded workflow with measurable outcomes;
5. a usable human escalation route;
6. privacy/security complexity appropriate for the experiment; and
7. enough difference among domains to prove federation rather than duplicate the same use case.

## Suggested scope stages

### Stage 0 — Architecture, contracts, and 3-day compatibility spike

- Freeze `architecture/contracts-v0.md` (manifest schema, unified A2A execution envelope, result taxonomy, in-process skill signature/revocation contract) and pre-provision `/24` subnets and firewall egress approvals **before day 1**.
- Run a **3-day private-network compatibility spike** in the Zone 1 spoke (Canada Central): 1 Front Door agent (Python/MAF on **ACA Plan B in spoke, the proven baseline**; a Foundry Hosted Agent only if `WP-01A` clears), leaf specialists as MAF containers on ACA (Foundry Prompt Agents only if enabled) (Courts, Housing, Benefits), Git → asymmetrically signed Blob bundle → 1 Zone 1 Azure AI Search service (capability index + 3 domain indexes) + signed revocation list, and 1 spoke APIM instance wrapping mocked Azure Functions MCP servers (`estimate_filing_fee`, `check_rtb_deadline`), testing go/no-go questions `Q1–Q6` on a 50–80 utterance smoke set.
- Build the 200+ golden-utterance evaluation set in a **parallel SME track** (including ambiguous jurisdiction, stale references, injection, and unauthorized tool attempts), measuring **routing coverage alongside precision** (>95% precision, structural 0 unauthorized tool calls) before production pilot.

### Stage 1 — Responsible production pilot (Zone 1 public read-only first)

- Anonymous front door using public authoritative BC.Gov web/PDF RAG pipelines only, capped at **2 LLM hops** (intermediate domain front doors are rule/registry nodes), plus an independent static fallback site in both Canadian regions (Storage static website behind AFD origin-group failover).
- Route to **Small Claims** and **Residential Tenancy** for public guidance/form/fee assistance; **Benefits** limited to public eligibility triage + warm deep-link/citizen-carried summary handoff (no Zone 1 Service Bus PII queue).
- Real spoke APIM MCP gateways (plus read-only public MCP endpoint + signed static agent-card JSON for external AI agents), asymmetric Key Vault signing + emergency kill-switch revocation (`<= 60s`), **one Zone 1 Entra Agent Identity Blueprint with distinct least-privilege domain `AgentIdentity` registrations**, Defender for Cloud AI threat protection, and W3C OpenTelemetry tracing. (Defer Cosmos registry, Agent 365 sync, inline Groundedness, and Canada East agent DR to Stage 2+.)

### Stage 2 — One deterministic task per domain

- Add one deterministic workflow or governed MCP/API capability per domain.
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

- High-confidence routing on agreed benchmark scenarios.
- Safe clarification or escalation when confidence is low.
- No unauthorized capability appears as an eligible candidate.
- Source provenance is visible and stale content is detected.
- Tool access is least-privilege and independently authorized.
- Typed handoffs meet minimization and audit requirements.
- Human handoffs include a useful summary and do not force citizens to start over.
- Service owners agree the result improves—not merely deflects—the interaction.

## Hardening gate amendment (2026-11-24)

Stage transitions also require [ADR-016–018](adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity) and [Q7–Q13](04-open-questions.md#2026-11-24-hardening-decisions-and-release-evidence). Stage 0 remains synthetic-only; Stage 1 never inherits the POC's authentication, TLS or residency gaps. Stage 2 Zone 1 tasks are public, read-only/deterministic; citizen-record writes wait for Stage 3 identity/approval evidence. No automatic Foundry migration or Agent 365 export is implied.
