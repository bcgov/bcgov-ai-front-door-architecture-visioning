# BC.Gov AI Front Door: Architecture Review (post ADR-001..013 and gap fixes)

## 1. Executive Verdict

**Conditional go for the 3-day spike. Not yet ready for the Zone 1 public pilot. Not ready for Zone 2.**

The design is now sound in its main ideas:
- governance is central, while discovery is federated;
- each level discloses only what the next step needs;
- trust zones are enforced in infrastructure, not prompts;
- routing combines rules with an LLM;
- signed artifacts include a kill-switch;
- a fallback works without any LLM.

Five problems remain:
1. **The docs still contradict each other** on signing, identity and data partitioning. The gap fixes were added in some places without updating others.
2. **The architecture assumes Foundry can do things the spike hasn't proven yet.** Two examples: declarative Prompt Agents enforcing execution budgets, and Hosted Agents running on a private network in Canada Central.
3. **The spike scope is too large for 3 days.** Inside the BC Gov landing zone, provisioning alone can take that long.
4. **The plan to grow from 3 domains to all of BC is limited by two things that aren't throughput.** Routing precision drops as more services overlap, and Azure AI Search has per-service index limits. Search query volume is not the constraint.
5. **Zone 2 identity has a cross-tenant gap that nobody has named.** Entra External ID, which handles citizen login, is a separate tenant from where Entra Agent ID agents likely live, and On-Behalf-Of (OBO) token exchange does not cross tenants.

None of these require redesign. They need doc fixes, firm contracts, a spike that makes go/no-go decisions, and a few things removed.

---

## 2. Strengths & Resolved Gaps

| Area | What's now right |
|---|---|
| **Separation of planes** | Agent 365 is firmly out of the request path (ADR-008). Discovery is separate from authorization (ADR-004). A2A is for agent-to-agent and MCP is for agent-to-tool (ADR-011). This is the most important structural decision, and it is consistent across all docs. |
| **Hybrid routing (ADR-010)** | Hard legal boundaries are handled by rules, not the LLM. This correctly rejects a chain of LLMs delegating to LLMs as the default. |
| **Execution contract (ADR-011)** | The deadline, `max_depth`, budgets, `operation_id` idempotency key, visited-capability list and circuit breakers fix the loop and retry-storm gap. |
| **Signing (ADR-012)** | Asymmetric Key Vault keys replace hash-only checks, and revocation is separate from Search refresh. This closes the "swap both the artifact and its hash" attack. |
| **Independent fallback** | It no longer depends on Search, so it removes a hidden single point of failure. |
| **Data lifecycle** | Per-chunk freshness metadata (`effective_from`/`expires_at`, `embedding_model`, `index_release`), alias-based rollback, and failing closed on expired high-impact guidance are production-grade. |
| **Landing-zone realism** | The `/24` IP budget, multi-IP Private Endpoints, hub DNS policy, `Deny-VNet-Creation`, and the need for a VNet-connected runner are the details that usually sink Azure projects in BC Gov. They are already written down. |
| **Ingestion hygiene** | `safe_load`, stripping hidden Unicode and comments, Markdown sanitization, and treating RAG content as untrusted address second-order prompt injection. |
| **Starting topology** | One Zone 1 Search service with separate domain indexes, split only when SLOs justify it, is the right "start small" call. |

---

## 3. Remaining Blind Spots, Contradictions, or Over-Engineering Risks

### 3.1 Contradictions between documents (fix before the spike)

| # | Contradiction | Where | Resolution |
|---|---|---|---|
| C1 | **Signing language is stale.** ADR-012 rejects "digest-only SHA-256", but several docs still say "SHA-256 signed". | `00-start-here` table, `02-architecture` registry bullet, `data-architecture` §3 | Use one phrase everywhere: "asymmetrically signed release bundle (Key Vault key; SHA-256 digest inside the signature)". |
| C2 | **Identity model is ambiguous.** Some places say "a Zone 1 Entra Agent Identity" (one). Others say "distinct AgentIdentity per domain". `data-architecture` says "ephemeral AgentIdentity tokens", which mixes up the identity object with its tokens. | `02-architecture` trust zones, ADR-005, `data-architecture` §5 | Write the model down: **Blueprint per zone → AgentIdentity per published agent (at least one per domain) → short-lived tokens**. **Must verify:** Foundry may create its own blueprint or identity when an agent is published, and may give unpublished agents a shared project-level identity. If so, "one blueprint per zone" may fight the platform. This becomes a spike question (Q5 below). |
| C3 | **Cosmos partition key conflict.** `technology-architecture` says hierarchical `/trust_zone/domain_id`, while `data-architecture` says container-specific keys. Also, if zones are physically separate accounts, `trust_zone` as a key is constant and adds nothing. | Tech §4 vs Data §1 | Registry: `/domain_id`. Sessions: `/session_id`. Tasks: `/task_id`. Drop `trust_zone` from keys and put it in account boundaries instead. |
| C4 | **Session state has two owners.** Foundry Hosted Agent memory snapshots and durable state, and also Cosmos session checkpoints. | App §2, Data §4, Tech §4 | Pick one source of truth per kind of state. Recommendation: Foundry owns conversation and thread state. Cosmos owns only BC-owned task and idempotency records. |
| C5 | **Foundry "standard setup" brings its own Cosmos, Storage and Search, and the docs don't account for it.** Foundry Agent Service with your own resources binds to Cosmos (threads), Storage (files) and AI Search (vector stores). | Not documented | Decide whether these are the same resources as the registry or knowledge stores (recommendation: separate accounts, or at least separate databases and indexes). Count their Private Endpoints and subnets in the `/24` budget. |
| C6 | **APIM placement.** Tech §2 puts APIM in the **hub VNet**, but the hub is platform-owned and teams can't deploy there. | Tech §2 | State one of two options: (a) a workload-owned APIM in the spoke, or (b) a platform-provided shared APIM. This drives tier, cost and per-zone isolation (see 3.4). |
| C7 | **Search "indexes vs services".** Principle 4 and `02-architecture` say zone-partitioned *indexes*. ADR-005 says separate *services* across zones. | Principles §4 vs ADR-005 | Make it consistent: "separate **services** across zones; separate **indexes** within Zone 1". |
| C8 | **Token-limit policy is in the wrong place.** `llm-token-limit` sits on the APIM MCP tool path, but token budgets apply where model calls happen. Foundry agents call models inside Foundry, not through your APIM. | App §3 | Enforce token budgets through model deployment quotas and limits, and in the Front Door orchestrator. Use APIM for call counts, rate and quota on tools. Only put APIM in front of model traffic if Foundry's AI-gateway integration is confirmed for your setup. |
| C9 | **Anonymous Zone 1 vs "warm handoff".** Zone 1 promises "zero intentional PII", yet Stage 1 pushes typed handoff envelopes to Service Bus for named teams. A human can't reach an anonymous citizen without contact details, which are PII. | Data §4, MVP Stage 1 | Zone 1 escalation = route, hours, phone and booking deep-link, plus a **summary the citizen can carry** (a reference code or printable text). Push to a queue only after explicit consent to share contact details. That consent step is effectively a Zone 2-lite flow and needs PIA coverage. |

### 3.2 Gaps between what the architecture assumes and what the platform can do

**Prompt Agents probably can't enforce the execution contract.** ADR-011 says every hop must pass on deadlines, budgets and trace context. Declarative Prompt Agents don't run your code, so they likely can't decrement `max_depth`, check the visited list, or add custom headers to the MCP calls they make. Consequences:
- Enforce budgets **on the caller side** (the Front Door Hosted Agent) and **on the tool side** (APIM). Treat Prompt Agents as leaf nodes that never delegate further.
- Any domain that needs to delegate onward (Courts → Provincial Court → Small Claims) must be a **Hosted Agent**, or better, a **deterministic routing table** (see 3.3).

**Progressive disclosure with Prompt Agents needs a skill-loader contract.** A Prompt Agent's instructions are fixed when it is deployed. Loading `SKILL.md` on demand means calling a tool (for example `get_skill(capability_id, version)` through APIM). That tool must be where the signature and revocation check happens, so "runtime loaders verify signatures" has a concrete enforcement point. Currently it doesn't.

**Hosted Agents may not be available in the region and network you need.** The whole design depends on Foundry Hosted Agents running on your own VNet in Canada Central, with memory snapshots, A2A endpoints and PTU. If any of these is unavailable (or preview-only) in Canada Central, you need a named **Plan B**: run the same MAF container on **Azure Container Apps** in your own spoke. You already run ACA there, and a Hosted Agent is essentially a managed container. With MAF code, this is a hosting swap, not a redesign. Write it down now so a spike failure doesn't become an architecture crisis.

**Model deployments must stay in Canada.** "Global Standard" and some Model Router configurations can process inference outside Canada. Allow only **Regional Standard or Provisioned (Canada Central)** deployments, block Global deployment types with policy, and confirm PTU spillover stays in-region. Also verify that Prompt Shields, Groundedness detection and Task Adherence are available in Canada Central. If one isn't, it either gets called cross-region (a residency issue) or is dropped.

**Azure Front Door residency is not on the open-questions list.** AFD terminates TLS at global edge PoPs, so citizen prompts are decrypted at the edge, possibly outside Canada (for example Seattle), and WAF logs may include request content. Add this to `04-open-questions` next to the Agent 365 residency question.

### 3.3 Federation and vector-database pragmatism at provincial scale

At provincial scale, Search query throughput is not the bottleneck. These are:

1. **Routing precision degrades as services overlap.** At dozens of ministries, intents overlap (deposit, eviction, debt, benefits clawback, small claims). A flat capability index with semantic ranking will produce confident but wrong top-1 results. Mitigations: required `exclusions`, rule pre-filters, a confidence-margin threshold that triggers clarification, and per-domain stratified golden sets that are re-run whenever *any* domain publishes. A new ministry's manifest can reduce routing quality for existing domains, so publishing needs a **cross-domain regression gate**, not just checks on the new domain.
2. **Index and indexer limits per service.** Each domain has a knowledge index, and alias rollback keeps about 2× releases. Add capability-index releases and indexers, and a 30-ministry Zone 1 will exceed S1's index and indexer limits well before it hits query limits. Shared Private Link counts per service are also limited. Plan the move to S2, or to multiple Search services, by **index count**, not QPS. Also verify whether index aliases are GA, since your rollback plan depends on them.
3. **Fanning out queries to domain registries at runtime.** Avoid it. Answer the open question in `04` this way: **domains own and author their capabilities; the central pipeline compiles them into one index.** Domains publish signed manifests, and the central pipeline builds the Level-1 index (domain entries plus promoted high-traffic leaves). Each domain keeps its own leaf index. Cap any request at **two registry lookups**, and cap multi-intent shortlists at k=2–3 domains.
4. **The recursive example contradicts ADR-010.** `BC.Gov → Courts → Provincial Court → Small Claims → skill` is four LLM hops if each level is an agent. Make the intermediate "front doors" **registry or rule nodes, not LLM agents**. Use at most 2 LLM hops (Front Door hybrid, then specialist). Domain front doors become LLM agents only when they demonstrably need to reason.
5. **The Cosmos registry is a third copy of the truth.** Git, Cosmos, Search and Agent 365 all hold manifests. For the spike and Stage 1, use **Git → signed bundle in Blob → Search index**, plus a small signed **revocation list** cached with a short TTL. Add Cosmos when health and approval workflows actually need a database.
6. **Deterministic rules are oversimplified.** CRT vs Small Claims depends on **claim type × amount**: CRT also covers strata, motor-vehicle injury and other categories with different limits, and residential tenancy disputes generally go to RTB. Your demo case shows this. A **$6,000 deposit** goes beyond the usual RTA cap of half a month's rent, which may mean the tenancy isn't covered by the RTA. That is exactly the right clarifying question to ask; confirm with SMEs. Thresholds belong in **versioned rule data with `effective_from`**, not in ADR text or prompts. Today they are hard-coded in six documents.
7. **Surge events specific to BC.** Wildfire and flood evacuations, benefit payment days and rule changes cause sudden spikes. Emergency guidance should be a **deterministic, high-priority, cacheable capability** served from the static or fallback tier, not routed through the LLM.

### 3.4 Network and capacity risks for the spike

- **The `/24` is likely the first hard blocker.** Rough subnet sizing, to be verified:
  - Foundry agent subnet (delegated `Microsoft.App/environments`): about `/27` minimum, more recommended.
  - ACA workload-profile environment: `/27`.
  - APIM (v2 VNet integration or classic internal): `/27`–`/28`.
  - PE subnet: Search, Cosmos ×2 IPs, Storage, Key Vault, ACR, Foundry ×3, plus the Cosmos, Storage and Search that Foundry's standard setup adds.
  - Runner subnet.

  Zone 1 probably needs a **second `/24` before the pilot**. Start that service request now.
- **Spoke-to-spoke is off by default.** If each zone gets its own Project Set (good isolation), a shared APIM across zones would need spoke-to-spoke routing. Plan **one APIM per zone**, or APIM workspaces with workspace gateways (premium-tier cost). Decide the tier early: Standard v2 vs Premium v2 vs classic Premium. Choose based on MCP-server feature support, inbound Private Link from AFD Premium, and cost.
- **Firewall egress lead time.** Hosted Agents, Foundry and indexers need egress approvals through the hub firewall. Treat these service requests as critical-path, not spike-day work.

### 3.5 External AI agent ingress (ADR-013)

- **"Legitimate vs abusive" can't be enforced without identity.** In anonymous Zone 1 every caller looks the same. Define **two tiers**:
  - **Anonymous agents:** strict per-IP/ASN quotas, cached authoritative-content responses only.
  - **Verified agent platforms:** mTLS or HTTP Message Signatures (RFC 9421 / web-bot-auth-style), a registered client ID, and higher quotas.

  Exclude the A2A path from WAF JavaScript challenges and CAPTCHA, which break agents.
- **A2A-only ingress limits reach.** Many consumer assistants call **MCP servers** or OpenAPI, not A2A. A public, read-only **MCP endpoint** (search services, get guidance, fee and deadline lookups) plus a static machine-readable directory may serve more agents than A2A, at lower cost.
- **Don't put an LLM behind another LLM by default.** For external agents, prefer returning **deterministic, cited, structured data** (capability, source, effective date, next step, human route) over generated prose. That halves hallucination risk and makes the relay-liability question in `04` easier.
- **The fallback doesn't cover agents.** ADR-012's fallback is for human web users. Publish a **signed static agent-card or service-directory JSON** from the same independent origin, so external agents degrade gracefully too. Use the A2A Agent Card signature mechanism rather than inventing one.

### 3.6 Zone 2 BCSC OBO readiness: not ready (correctly deferred, but name the blocker)

- **Cross-tenant identity gap.** Entra External ID runs as a separate external tenant, while Entra Agent ID agents likely live in the workforce tenant. OBO exchange does not cross tenants. Before Stage 3, answer: *which tenant hosts the Zone 2 blueprint, and where are citizen tokens issued and validated?*
- **Plan B that doesn't depend on Entra OBO maturity:** a BC-owned token service exchanges the BCSC or External ID token for a **downscoped, audience-restricted, short-lived transaction token** (RFC 8693-style), carrying opaque `sub`, LoA and consent scope. The agent calls APIM with **its own AgentIdentity token plus the citizen context token**, and APIM validates both.
- **External agents in Zone 2** need BC.Gov to act as an OAuth authorization server for third-party clients, with consent and revocation UX. "Out-of-band confirmation" needs a concrete mechanism, for example a CIBA-style backchannel to the BCSC app. Verify what BCSC supports.
- **Recommendation:** a separate **2-day identity spike** before Stage 3, run as its own track rather than inside the 3-day spike.

### 3.7 Over-engineering risks for Stage 0 and 1

Defer or cut:
- **Agent 365 sync.** Licensing for anonymous public agents is unresolved and it adds nothing to the request path. Register agents manually until Zone 2.
- **Cosmos as the registry** (see 3.3 #5).
- **Service Bus for Zone 1** (see C9). Use deep-link handoff.
- **Inline Groundedness on every response.** It adds latency and is possibly preview. Run it sampled or async in Stage 1; make it inline only for high-impact capabilities.
- **Active-passive agent DR in Canada East.** Model and Hosted Agent availability there is thinner. For Stage 1, DR is the **static fallback**.
- **Copilot Studio Zone 3 landing-zone detail** in the MVP-facing docs. Move it to an appendix.
- **A "signed" static fallback at runtime.** Browsers won't verify the signature. Signing matters in the pipeline; at runtime, serve an immutable static site from a **separate origin** (Storage static website in both regions) with AFD origin-group failover.

### 3.8 Missing service levels

There is no **end-to-end latency budget**. Rule classification, Search with semantic ranking, an optional clarification turn, an A2A hop, the specialist LLM, the skill load, an MCP call through APIM, and content-safety checks at several points can push p95 past 10 seconds. The docs also have no **cost-per-conversation target**, no **revocation propagation SLO**, and no **fail-open/fail-closed rule** for when the revocation store is unreachable (recommendation: fail closed for tools, serve the static fallback for content).

---

## 4. Recommended Pre-Spike Checklist (Top 5 Actions)

### 1. Fix the contradictions and freeze a single "Contracts v0" doc (about half a day)
Resolve C1–C9. Add `architecture/contracts-v0.md` as the one normative source the ADRs point to. Move statutory thresholds out of prose into versioned rule data.

### 2. Publish four machine-checkable contracts with conformance tests
- **Capability manifest JSON Schema v0:** `kind`, `trust_zone`, `exclusions`, deterministic filter fields, escalation route, owner, health and approval.
- **One envelope as an A2A extension.** Merge the ADR-006 handoff and ADR-011 execution budget into one versioned schema carried in A2A message/task metadata, with a published extension URI.
- **Result/outcome taxonomy:** `completed | needs_clarification | escalated | refused_policy | budget_exceeded | dependency_failed | revoked`, with RFC 9457 mapping and provenance fields (`source_id`, `source_version`, `effective_from`).
- **Skill-loader and revocation contract:** the `get_skill` MCP tool verifies signature and revocation; signed revocation list format; propagation SLO (for example ≤60 s); fail-closed semantics.

### 3. Turn the spike into explicit go/no-go questions, each with a Plan B

| Q | Question | If no |
|---|---|---|
| Q1 | Do Hosted Agents run on your own VNet in Canada Central, under landing-zone policy? | MAF container on ACA in the spoke |
| Q2 | Can Prompt Agents expose or consume A2A, and do budget and trace headers survive to APIM? | Specialists become Hosted/MAF; Prompt Agents are leaf-only |
| Q3 | Which APIM tier gives MCP + AFD Private Link + schema validation inside the landing zone? | Choose tier/SKU; check per-zone cost |
| Q4 | Are regional-only model deployments, PTU spillover and Prompt Shields all available in Canada Central? | Block Global with policy; adjust guardrails |
| Q5 | What identity does APIM actually see per domain (blueprint/identity claims)? | Adjust ADR-005 to match Foundry's identity model |
| Q6 | Does the measured IP footprint fit the `/24`? | Second `/24` request (file now) |

Do this **before day 1:** pre-provision infrastructure and file firewall-egress and address-space service requests. The 3 days are for testing, not provisioning. Move the 200-utterance golden set to a **parallel SME track starting now**. Score the spike on a 50–80 utterance smoke set.

### 4. Flatten and cut scope for Stage 1
- Use at most 2 LLM hops. Domain "front doors" are rule or registry nodes.
- Use Git → signed Blob bundle → Search, with no Cosmos registry.
- Zone 1 escalation is a deep-link plus a summary the citizen carries; no Service Bus.
- Defer Agent 365 sync, agent DR in Canada East, and inline Groundedness.
- Answer the federation question: domains own and author their capabilities, the central pipeline compiles them into one index, and every domain publish passes a cross-domain routing regression gate.

### 5. Set the service levels the pilot will be judged on
- p95 latency budget per hop (for example routing ≤800 ms, first token ≤3 s, full answer ≤8 s).
- Cost per conversation and a token budget per capability.
- Revocation propagation ≤60 s.
- Static-fallback activation ≤30 s.
- Surge playbook (wildfire or emergency mode goes deterministic).
- Per-domain stratified precision **and** coverage targets.
- Proof that "0 unauthorized tool invocations" is **structural**: APIM rejects negative tests, not just that the model behaved.

Start the separate **Zone 2 identity spike** (tenant topology, BCSC federation, transaction-token Plan B) so it doesn't hold up Stage 3.

**Bottom line:** the architecture is right. What's left is turning prose into contracts, turning platform assumptions into tested yes/no answers with fallbacks, and removing anything Zone 1 doesn't need yet. Do those three things and the spike will produce a decision, not just a demo.
