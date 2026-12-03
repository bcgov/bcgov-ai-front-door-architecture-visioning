# Business architecture (TOGAF Phase B)

Maps citizen and external-agent journeys, federated business domains, service value streams, and human-in-the-loop accountability.

## Actors and channels
- **Human citizens and small businesses:** Interact via BC.Gov web, mobile, and accessible channels without needing to know which ministry or branch owns a service.
- **External citizen/business AI agents:** Third-party or personal assistants (e.g., Grok, Muse, Duet, Autopilot) acting on a citizen's behalf via governed A2A v1.0 endpoints.
- **Domain service owners and SMEs:** Ministry teams accountable for capability manifests, rules, authoritative content, evaluation sets, and escalation routes.
- **Human service staff:** Court Registry, Clicklaw, Justice Access Centres, Residential Tenancy Branch, and SDPR contact centres receiving warm handoffs with minimized context summaries.

## Federated business domain candidates (selection pending)
New ministries and service areas onboard incrementally by registering capabilities under shared manifest and evaluation contracts. The registry describes outcomes and capability types, not “agents” only: authoritative content, AI specialist, deterministic form/workflow, API, MCP tool, form redirect, or human service.

| Domain (`id` prefix) | Ministry / Branch Owner | Initial Scope & Deterministic Boundaries | Trust Zone | Human Escalation Route |
|---|---|---|---|---|
| **Courts** (`bc.gov.courts`) | Ministry of Attorney General — Court Services Branch | **Provincial Court:** Small Claims (`$5,001–$35,000`), Family (FLA), Traffic/Tickets, Criminal; **Supreme Court:** Probate & Estates (P1–P25 forms), Civil (`> $35,000`), Divorce/Property; **Court of Appeal**; plus deterministic boundary routing to **CRT** (Small Claims `<= $5,000`, strata, MVA) and **RTB**. Civil/probate/family connect to **CEIS / Court Services Online (CSO)**; criminal connects to **JUSTIN**. | Zone 1 (Public Read-Only) | Court Registry / Clicklaw / Justice Access Centre |
| **Housing / Residential Tenancy** (`bc.gov.housing`) | Ministry of Housing — Residential Tenancy Branch | Eviction notice timelines, rent-increase rules, security deposit disputes (clarifies RTB vs. Small Claims overlap) | Zone 1 (Public Read-Only) | RTB Information Officers / Service BC |
| **Benefits / Income Assistance** (`bc.gov.benefits`) | Ministry of Social Development and Poverty Reduction (SDPR) | Public eligibility triage and navigation first; demonstrates sensitive-topic escalation and **Zone 2** auth boundary | Zone 1 Triage → Zone 2 Pilot | SDPR Contact Centre / Employment & Assistance Workers |

The Courts / Small Claims row is the evidence-backed seed. Housing and Benefits are illustrative candidate domains from earlier discussions, not researched recommendations or approved pilot scope. Their owners, service evidence, content, human route, volume, outcomes, and privacy/security suitability must be verified before selection.

## Outcome-first service discovery

Citizens and their authorized assistants should be able to describe the outcome they need without knowing which ministry, website, agent, or process provides it. The Front Door discovers the smallest suitable governed route—not only an agent. The existing [capability contract](contracts-v0.md#1-capability-manifest-schema-v0) represents `authoritative_content`, `deterministic_api`, `web_form_redirect`, `a2a_v1`, and `human_service` capabilities.

The route may return authoritative knowledge, direct a person to a web form, run a deterministic process or approved tool, delegate to an agent when reasoning is useful, or connect the person to a human service. A tool can be an implementation mechanism for an outcome; it does not need to be presented as a standalone agent. Discovery identifies eligible candidates but does not authorize access or action: enforce trust zone, identity, approval, and resource permissions before invocation.

## Core value streams
1. **Public goal discovery and guidance (Zone 1):** Citizen or external agent states a goal → Front Door finds an eligible content, workflow/API, form, specialist-agent, or human-service route → returns grounded information, a clear next step, or a staffed route with provenance.
2. **Authenticated citizen service (Zone 2):** Citizen authenticates via BC Services Card (or delegates OAuth/OIDC consent to an external agent with out-of-band confirmation) → Front Door selects the authorized deterministic or agent-assisted service path → bounded action is confirmed and receives required human review.
3. **Domain capability onboarding and assurance:** Ministry service owner publishes a versioned capability contract for authoritative content, a deterministic workflow/API, a form route, a human service, or an agent where needed → central validation checks schema, ownership, exclusions, approvals, and applicable evaluation gates → approved metadata is published to the runtime registry and synchronized to Agent 365 as governance metadata.
4. **Form and document processing as a shared service:** Courts alone have 400-500 forms, and government has thousands. Building one application per form is not viable. Front Door **discovers** a shared, owned and maintained document-processing platform instead of building one: a form is versioned data (schema, extraction template or model, validation rules, review policy, downstream mapping), so adding a form is configuration rather than a project. The layers stay separate: capture (paper, scan, email, online form) → processing (OCR, classification, extraction, confidence gating, human review) → deterministic rules → integration adapters to case-management systems, which remain the system of record. Business areas supply only their form catalogue and adapters. Engine choice (Document Intelligence, Content Understanding, custom OCR plus LLM) is the platform's concern. This is a planned dependency, not an approved decision; the platform is not yet in operational production. See [document-processing-platform-lessons](../research/document-processing-platform-lessons.md) and `TECH-024` to `TECH-026`.

## Emerging business consideration: publishing and brand in an agent-mediated ecosystem

**Strategic hypothesis, not an approved channel decision:** People may increasingly receive government information through personal assistants and other agents rather than by visiting a government website. The business capability should therefore publish trusted, current knowledge for both people and machines. This extends publishing beyond page production; it does not make websites obsolete or remove the need for direct, accessible government channels.

- **Publish knowledge as a governed service:** Maintain authoritative, versioned content with clear ownership, effective dates, jurisdiction, audience, provenance, and withdrawal/correction paths. Make it usable in accessible web pages and in structured, machine-readable forms that authorized agents can retrieve and cite. A generated answer is not itself the authoritative source.
- **Make government identity travel with the answer:** Preserve attribution to the responsible ministry or service, links to the source and its effective date, and a clear distinction between government-provided information and an agent's interpretation. A citizen should be able to inspect the source, reach the service, correct an input, or choose human help even when an intermediary presents the answer.
- **Extend, rather than fragment, the brand:** The enduring brand is the trusted public-service promise—who is accountable, what the information means, and how to act—not a proliferation of separately branded bots. Agent names, voice, and visual identity should fit an approved government/service identity system and must not imply authority beyond the service owner's mandate. Third-party assistants remain distinct intermediaries.
- **Broaden service-design practice:** Web and UI/UX expertise remains essential for accessible direct service, fallback, and complex tasks. Teams may also need content design for machine consumption, conversational and multimodal interaction design, service blueprinting across human/agent handoffs, and evaluation of whether agents preserve meaning, provenance, accessibility, and escalation routes. This is an evolution of the discipline, not a presumption that web designers should be replaced.
- **Measure service outcomes across channels:** In addition to page visits and campaign reach, assess whether people and their agents find current authoritative information, complete the intended task, understand the source and limits, and can reach a person when needed. Do not equate fewer website visits or fewer human contacts with success without evidence of safe, equitable resolution.

This hypothesis depends on platform behavior, citizen preference, governance, and evidence that machine-readable publication improves service outcomes. Keep the web as a first-class, accessible channel and source of direct service unless an accountable service owner approves a change based on evidence.

## Business boundaries
- **Legal information vs. legal advice:** Courts agents provide procedural information and form checklists; requests for legal advice or outcome prediction trigger immediate human escalation.
- **Hard statutory thresholds:** Monetary and jurisdictional rules (e.g., CRT <= $5,000 vs. Small Claims $5,001–$35,000) are enforced deterministically, never left to LLM guesswork.

## Service accountability and release boundaries (2026-11-24)

These are proposed target obligations, not evidence of deployment or enterprise approval. The provincial product owner is still unassigned; role names below identify accountability to resolve before release. See [ADR-016](../adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity).

| Boundary | Accountable service role | Permitted purpose and data | Release and human-review obligation |
|---|---|---|---|
| Zone 1 — anonymous public | Provincial product owner for routing; ministry owner for each published answer and escalation route | Public information and minimized routing facts. Anonymous text can still contain personal information; no case lookup, filing, personal-document upload, or employee authoring | Plain-language collection notice, AI/legal-information disclaimer, cited effective sources, accessible human contact. No claim that a referral was received without acknowledgement |
| Zone 2 — authenticated citizen | Ministry service owner and system-of-record custodian | Subject- and purpose-scoped citizen records after verified authentication, authority and consent where required; Protected B handling when classified | Bind confirmation to exact action, recipient, data and expiry. A designated authorized human reviews consequential filings/decisions under the service's approved process; an agent cannot attest for a citizen |
| Zone 3 — employee | Ministry internal service owner and delegated business approver | Employee-authorized case work or prescribed-form policy authoring in separately isolated resources; employee login alone does not grant every case or policy privilege | Role/object authorization, separation of author/reviewer/publisher for prescribed forms, recorded approval and correction route |

The domain owner owns legal boundaries, rules, content freshness and benchmark cases. The platform owner owns private ingress, gateway policies, identities and incident isolation. Privacy, security and records officers approve collection/use/disclosure, retention and risk treatment; they do not delegate these decisions to an LLM. Cross-program handoff requires a recorded purpose and approved data-sharing authority, not just a matching registry result.

Human-in-the-loop (HITL) routes must declare a receiving team, hours, expected acknowledgement time, accessible alternatives and what the user sees when no receiver is available. Legal advice, uncertainty about jurisdiction, disputed facts, distress and explicit requests for a person exit automated guidance. Preserve the ability to correct supplied facts and challenge consequential outcomes. Published monetary examples above are illustrative; only effective-dated, SME-approved rules can decide a jurisdiction, including exceptions and claim type.

## Privacy and residency interpretation

The Freedom of Information and Protection of Privacy Act (FOIPPA) section 30.1 was repealed; do not describe Canadian-only processing as its current blanket requirement. The architecture retains Canadian processing as a proposed Protected B/landing-zone design constraint, subject to the applicable policy, Privacy Impact Assessment (PIA) and Security Threat and Risk Assessment (STRA). Collection authority, notices, disclosure and records schedules require service-specific review. [Current Act](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/96165_03), [outside-Canada storage regulation](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/294_2021).

Canada-hosted compute alone does not establish compliance: model inference, abuse monitoring, edge TLS termination, diagnostics, backups, support access and governance exports are separate data flows. Zone 1 release still needs privacy review because unsolicited personal information is foreseeable. Named approvers and receiving-team commitments remain release gates in [open questions](../04-open-questions.md).
