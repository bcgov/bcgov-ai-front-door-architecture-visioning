## 1. Executive Assessment

**The architecture is a credible starting point, but its provincial scaling and isolation claims are not yet demonstrated.** Its strongest decisions are capability-based discovery, deterministic routing, minimal handoffs, and keeping Agent 365 outside runtime discovery.

The principal weakness is treating several distinct properties as interchangeable:

- Progressive disclosure reduces context size; it does not guarantee throughput or latency.
- Separate indexes, projects, identity blueprints, and APIM products do not by themselves establish complete security or capacity isolation.
- Managed agent hosting does not establish application-level recovery, retry safety, or regional failover.
- WAF protection does not establish a model-token spending limit.

> **Current interpretation (2026-12-03):** This review describes a multi-domain proof scenario, but it did not establish Courts, Housing, and Benefits as the evidence-selected service portfolio. Treat the minimum evidence-selected capability set as the current scope; preserve Small Claims as the demonstrated seed and apply the selection gate in [05-mvp-three-domains.md](../../05-mvp-three-domains.md).

Proceed with a multi-capability **Zone 1 prototype**, followed by a tightly bounded public pilot. Before expanding, establish enforceable execution budgets, an explicit resource-isolation matrix, content lifecycle controls, and measured platform compatibility.

This review uses only the supplied material. Statements about current Foundry features, regional availability, A2A support, APIM policies, and networking combinations remain **deployment assumptions requiring validation**, rather than verified platform guarantees.

## 2. Top Architectural Gaps & Risks

| Priority | Gap and concrete failure mode | Recommended correction |
|---|---|---|
| **Critical** | **Isolation is overstated.** ADR-005 describes separate Search indexes as physical separation. Shared service credentials, capacity, or broadly scoped managed identities could still expose multiple domains or zones. APIM products are insufficient without authorization on every invocation. | Define isolation separately for identity, data, compute, network, capacity, administration, and deployment. Use separate Search services and supporting resources across trust zones by default; enforce least privilege within each zone. |
| **Critical** | **SHA-256 is described as a signature.** An attacker able to replace both an artifact and its digest can pass a hash-only check. | Sign a canonical artifact digest with an asymmetric key protected by Key Vault. Verify signer, version, digest, approval, and revocation. Hashes remain useful for integrity and content addressing. |
| **Critical** | **Zone 2 delegation is assumed before its token flow is proven.** BCSC authentication does not automatically establish an interoperable OBO chain through External ID, Agent ID, A2A, APIM, and ministry APIs. | Build a token-flow proof before selecting a citizen-specific pilot. Specify issuer, audience, scopes, actor, citizen subject, assurance, expiry, revocation, and authorization at each hop. Never trust identity claims merely because they appear in the handoff envelope. |
| **High** | **Recursive delegation lacks execution limits.** A routing loop or retry storm can consume tokens and exhaust downstream capacity. | Propagate an absolute deadline, maximum depth, total call/token budget, cancellation, and visited-capability identifiers. Give each domain a concurrency limit and circuit breaker. |
| **High** | **The platform feature bundle is unproven.** Hosted Agent networking, snapshots, recovery, A2A endpoints, Prompt Agent tools, guardrails, Model Router, and PTU are presented as a compatible package in Canada Central/East. | Maintain a compatibility matrix for the exact resource type, API version, model deployment, region, network configuration, and runtime. Exercise the complete private-network path in a deployment spike. |
| **High** | **Registry publication is eventually consistent but described as atomic.** Cosmos DB, Search, Blob, and Agent 365 can disagree after partial publication. A withdrawn capability could remain discoverable. | Publish immutable release bundles. Index a release before activating it; revalidate approval and revocation at invocation. Make synchronization idempotent and monitor lag. Agent 365 synchronization must not block citizen requests. |
| **High** | **No authoritative stale-content removal mechanism.** A withdrawn fee schedule or deadline rule can survive in chunks, answer caches, and active sessions. | Add source versions, effective dates, expiry, tombstones, deletion propagation, and cache invalidation. Establish owner-approved freshness targets and fail closed for expired high-impact guidance. |
| **High** | **Edge controls are confused with economic admission control.** Small, valid requests can trigger expensive model calls and broad fan-out. | Enforce input/output limits, per-client and per-domain budgets, maximum concurrent tasks, and bounded fan-out before inference. Maintain an application-level spend ledger for model calls that APIM cannot observe. |
| **High** | **The fallback shares a dependency with the primary route.** Search failure disables both semantic routing and the proposed keyword fallback. | Keep a signed, last-known-good directory of public service links available independently of Search and the model. Include a static public fallback page and human contact routes. |
| **High** | **DR is presented as a routing configuration.** Front Door cannot restore unavailable models, regional quota, private networking, data, or incomplete transactions. | Define RTO/RPO per component and validate secondary-region availability and capacity. Test failover and failback, including in-flight task reconciliation. |
| **Medium** | **Operational capabilities are named but lack contracts.** OpenTelemetry, evaluation sets, queues, and cost visibility have no acceptance thresholds or owners. | Define trace propagation, release gates, ministry cost attribution, escalation service levels, queue expiry, dead-letter handling, and incident runbooks. |

Two further corrections matter:

- **Deterministic legal routing needs more than dollar thresholds.** Claim type, jurisdiction, exclusions, dates, and procedural circumstances must precede monetary tests. Encoding an incomplete legal rule deterministically makes the error repeatable.
- **Pseudonymous identifiers are not automatically “PII-free.”** Correlatable citizen identifiers and support records still require access controls, retention rules, and privacy review.

## 3. Vector DB & Foundry Federation Scaling Blueprint  
### Start Small → Provincial Scale

### A. Keep discovery federation separate from knowledge retrieval

Use this logical path:

```text
Front Door
  → compact capability directory
  → selected domain endpoint
  → domain-owned knowledge retrieval
  → authorized MCP tools through APIM
```

The provincial directory should contain capability metadata and endpoints, not copies of every ministry’s knowledge corpus.

For cross-domain questions, shortlist a small number of eligible domains and query them under a shared deadline. **Do not broadcast retrieval to every ministry.** Require domain responses to include source authority, effective date, jurisdiction, and uncertainty.

Raw vector similarity scores from different models or indexes should not be treated as directly comparable. Merge results through a common reranking procedure or domain-owned, evidence-bearing responses.

### B. Search and vector storage topology

| Stage | Recommended topology | Expansion trigger |
|---|---|---|
| **Three-domain prototype** | One Zone 1 Search service with a capability index and separate Courts, Housing, and Benefits knowledge indexes. Public/synthetic data only. | Establish retrieval quality, index size, concurrency, and ingestion cost. |
| **Public production pilot** | Share Zone 1 infrastructure where ownership and workloads permit. Reserve capacity or separate the capability directory if RAG queries and ingestion threaten routing latency. | Measured routing SLO violations, indexing interference, or insufficient capacity headroom. |
| **Authenticated pilot** | Separate Zone 2 Search service and data resources if retrieval is needed. Retrieve citizen records from authorized APIs by default rather than embedding entire case records. | Approved need for citizen-document retrieval and demonstrated deletion/access controls. |
| **Provincial scale** | Shared services for compatible, low-volume public domains; dedicated domain services for high volume, sensitivity, administration, or independent availability requirements. Zone 3 remains separate. | Explicit isolation, capacity, ownership, or recovery requirements—not ministry count alone. |

A shared multi-index service reduces fixed cost but shares capacity and operational failure modes. A service per domain improves independence but multiplies provisioning, private endpoints, monitoring, and baseline expense. **Separate by trust zone first; split within a zone when evidence justifies it.**

Treat multi-index retrieval as application orchestration unless the selected Search capability explicitly proves otherwise.

**Azure AI Search versus Cosmos DB integrated vector search**

- Prefer **AI Search** for the proposed public document retrieval workload where hybrid retrieval, relevance tuning, and document ingestion are central.
- Consider **Cosmos DB integrated vector search** when searchable objects already live in Cosmos and transactional updates plus partition-scoped similarity are the dominant workload.
- Keep Cosmos as the authoritative manifest/session store without automatically duplicating all knowledge vectors into it.
- Benchmark representative queries, update/delete propagation, latency, and total cost before choosing an additional vector backend.

The proposed `/trust_zone/domain_id` notation also needs clarification: a hierarchical partition-key definition is not simply a combined path. Registry, session, and task containers have different access patterns and should not inherit the same key design automatically.

### C. Embedding and content lifecycle

Record at least:

`source_id`, `source_version`, `chunk_id`, `content_hash`, `effective_from`, `expires_at`, `embedding_model`, `dimensions`, `chunking_version`, and `index_release`.

For embedding or chunking changes:

1. Build a new index release using the new configuration.
2. Re-embed the complete affected corpus.
3. Run retrieval and answer evaluations against the current release.
4. Switch routing through an alias or application configuration.
5. Retain the previous release for controlled rollback.

Never mix incompatible embedding spaces. Compression or dimension reduction must pass retrieval evaluation; storage savings alone do not establish suitability.

Deletion must be explicit. Do not assume the chosen Cosmos change-feed mode emits every required deletion event. Use tombstones or a verified deletion-capture mechanism, plus periodic source-to-index reconciliation.

### D. Foundry hosting and federation

**Hosted Agents:** Appropriate for custom orchestration, policy integration, deadline propagation, and controlled delegation. The team still owns application behavior, dependency maintenance, cancellation, recovery semantics, and image releases.

**Prompt Agents:** Appropriate for bounded specialists when their available tools, identity controls, networking, and execution behavior meet the domain contract. Simpler deployment is valuable, but does not justify assuming identical control surfaces to Hosted Agents.

A domain boundary need not introduce another model invocation. Use deterministic domain routing where possible; retain A2A at actual agent delegation boundaries.

Define an execution contract covering:

- Absolute deadline and remaining time budget.
- Task ID, correlation ID, operation idempotency key, and cancellation.
- Maximum delegation depth, fan-out, tool calls, and tokens.
- Bounded, jittered retries for transient read failures.
- No blind retries of writes; reconcile outcome by idempotency key.
- Per-domain circuit breakers and concurrency isolation.
- Durable task status for work exceeding the synchronous budget.

**A2A version selection alone supplies none of these operational guarantees.** Streaming improves perceived responsiveness but does not remove connection limits, timeouts, or cancellation requirements.

### E. Foundry projects and the `/24` constraint

Use a project per trust zone as a starting organizational boundary, then assign distinct domain identities and least-privilege permissions. Add projects or resource sets for independent administration, data access, capacity, and failure isolation.

Resolve the inconsistency between “one blueprint per trust boundary” and the MVP’s “blueprints per domain.” Document blueprint organization separately from the actual permission scope of each runtime identity.

Do not assume a project equals a private endpoint, subnet, or dedicated model quota.

The `/24` needs an explicit subnet budget covering:

- Delegated compute subnets and their minimum sizing.
- APIM topology.
- Actual private-endpoint IP allocations.
- Deployment surge and upgrade overlap.
- Runners and operational access.
- Future regional and domain expansion.

The source’s “251 usable” applies to an unsplit subnet; subdivision adds reservations and allocation constraints. Exact endpoint consumption depends on the deployed resource configuration. Request additional platform-approved address space or project sets before the first expansion that cannot fit safely.

## 4. Concrete Recommended Additions to Build First vs. Later

### Build first: prototype and public-pilot foundations

1. **A platform compatibility spike.** Demonstrate one private-network Hosted Agent → A2A specialist → APIM `/mcp` → backend path, including identity, tracing, timeout, and cancellation. Keep the three-day prototype focused on this evidence.

2. **A versioned execution envelope and gateway enforcement.** Add deadline, task ID, operation ID, release version, call budget, and consent reference. Authorization must derive from validated credentials and server-side policy.

3. **Signed releases and emergency revocation.** Implement genuine signing, staged publication, rollback, capability disablement, and tool disablement. Emergency deny controls must take effect independently of Search refresh.

4. **A minimal content pipeline.** Support source ownership, effective dates, reliable deletion, stale-source alerts, and retrieval regression tests.

5. **A release-gating evaluation harness.** Extend the 200 utterances with ambiguous jurisdiction, out-of-scope requests, stale references, cross-domain conflicts, injection, unauthorized tools, and downstream failures. Measure routing coverage alongside precision; otherwise excessive abstention can inflate the score. Zero unauthorized calls is a test requirement, not statistical proof of impossibility.

6. **End-to-end observability and cost attribution.** Propagate W3C trace context across A2A, MCP, and queue boundaries; use span links for asynchronous work. Attribute model tokens, retries, Search usage, Cosmos RU, compute, and shared gateway costs to capability and ministry. Keep raw citizen text out of routine telemetry.

7. **Admission controls and a working fallback.** Separate human and external-client capacity pools, enforce task budgets, and retain public service navigation when models or Search fail.

8. **A real escalation operating model.** Name the receiving team, hours, acknowledgement target, consent requirements, queue expiry, and citizen status channel. Service Bus alone does not create a warm handoff.

### Build before Zone 2 or broad external-agent access

- Prove the BCSC/External ID delegation flow and backend authorization.
- Introduce a government-hosted consent and confirmation journey accessible from third-party agents.
- Bind confirmation to the exact transaction, amount/resource, and operation ID; expire it and prevent replay.
- Keep government access tokens and citizen credentials out of prompts and general A2A payloads.
- Register external clients with appropriate scopes and revocation. A brand name or user-agent string does not establish legitimacy or supported protocol behavior.
- Add durable transaction state, idempotency, reconciliation, and auditable completion receipts.
- Validate resource isolation and incident controls through adversarial tests.

### Add later, when measurements justify them

- Dedicated Search services and Foundry resource sets for high-volume domains.
- PTU commitments for measured, sustained model demand.
- Automated ministry onboarding and conformance certification.
- Secondary-region recovery with proven model capacity and rehearsed failback.
- Broader cross-domain planning with bounded concurrency.
- Automated ministry chargeback and capacity forecasting.

Size these decisions from demand rather than population alone. For illustration—not a forecast—if 1% of 5.7 million citizens start one session daily, with six turns each, that is approximately **342,000 turns/day: 4 turns/second on average or 80 at a 20× peak**. At two model calls per turn and 2,000 total tokens per call, peak inference demand is roughly **19 million tokens/minute**.

That calculation makes the central scaling priority concrete: **measure and limit model calls per citizen outcome before multiplying agent tiers or infrastructure.**