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
