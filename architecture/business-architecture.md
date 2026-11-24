# Business architecture (TOGAF Phase B)

Maps citizen and external-agent journeys, federated business domains, service value streams, and human-in-the-loop accountability.

## Actors and channels
- **Human citizens and small businesses:** Interact via BC.Gov web, mobile, and accessible channels without needing to know which ministry or branch owns a service.
- **External citizen/business AI agents:** Third-party or personal assistants (e.g., Grok, Muse, Duet, Autopilot) acting on a citizen's behalf via governed A2A v1.0 endpoints.
- **Domain service owners and SMEs:** Ministry teams accountable for capability manifests, rules, authoritative content, evaluation sets, and escalation routes.
- **Human service staff:** Court Registry, Clicklaw, Justice Access Centres, Residential Tenancy Branch, and SDPR contact centres receiving warm handoffs with minimized context summaries.

## Federated business domains (Initial 3-domain MVP & organic growth)
New ministries and service areas onboard incrementally by registering capabilities under shared manifest and evaluation contracts:

| Domain (`id` prefix) | Ministry / Branch Owner | Initial Scope & Deterministic Boundaries | Trust Zone | Human Escalation Route |
|---|---|---|---|---|
| **Courts** (`bc.gov.courts`) | Ministry of Attorney General — Court Services Branch | **Provincial Court:** Small Claims (`$5,001–$35,000`), Family (FLA), Traffic/Tickets, Criminal; **Supreme Court:** Probate & Estates (P1–P25 forms), Civil (`> $35,000`), Divorce/Property; **Court of Appeal**; plus deterministic boundary routing to **CRT** (Small Claims `<= $5,000`, strata, MVA) and **RTB**. Civil/probate/family connect to **CEIS / Court Services Online (CSO)**; criminal connects to **JUSTIN**. | Zone 1 (Public Read-Only) | Court Registry / Clicklaw / Justice Access Centre |
| **Housing / Residential Tenancy** (`bc.gov.housing`) | Ministry of Housing — Residential Tenancy Branch | Eviction notice timelines, rent-increase rules, security deposit disputes (clarifies RTB vs. Small Claims overlap) | Zone 1 (Public Read-Only) | RTB Information Officers / Service BC |
| **Benefits / Income Assistance** (`bc.gov.benefits`) | Ministry of Social Development and Poverty Reduction (SDPR) | Public eligibility triage and navigation first; demonstrates sensitive-topic escalation and **Zone 2** auth boundary | Zone 1 Triage → Zone 2 Pilot | SDPR Contact Centre / Employment & Assistance Workers |

## Core value streams
1. **Public triage and guidance (Zone 1):** Citizen or external agent states a goal → Front Door routes to domain → specialist provides authoritative guidance, fee/deadline estimates, or form checklists with citations.
2. **Authenticated citizen service (Zone 2):** Citizen authenticates via BC Services Card (or delegates OAuth/OIDC consent to an external agent with out-of-band confirmation) → specialist executes bounded transactional workflow with human-in-the-loop (HITL) approval.
3. **Domain capability onboarding and assurance:** Ministry authors manifest + `AGENT.md` + `SKILL.md` in Git → central validation pipeline checks schema, exclusions, and evaluation gates → publishes to runtime registry and syncs inventory to Agent 365.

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
