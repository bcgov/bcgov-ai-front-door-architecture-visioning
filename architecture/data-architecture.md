# Data architecture (TOGAF Phase C — Data)

Defines where every data asset lives, how vector databases and registries are partitioned by trust zone, and how runtime data stays separate from governance telemetry. See [data-architecture.mmd](../diagrams/data-architecture.mmd).

## 1. Runtime capability registry (Discovery data)
- **Stage 0–1 (Git → Asymmetrically Signed Blob Bundle → Azure AI Search):** Domains author manifests in Git; the central CI/CD pipeline compiles, asymmetrically signs (Security Key Vault HSM; SHA-256 digest inside signature), and publishes immutable release bundles to Blob Storage and a single Zone 1 **Azure AI Search (Capability Index)**, alongside a short-TTL (`<= 30s`) monotonic signed **revocation list** (`crl_seq`, `expires_at <= 60s`).
- **Stage 2+ (Azure Cosmos DB):** Added when dynamic health/approval state requires a database, using container-specific partition keys (`/domain_id` for registry, `/task_id` for tasks—separate Cosmos accounts per zone, no redundant `trust_zone` key) and explicit **tombstones** for deletions.
- **Key rule:** Discovery data never grants authorization; deterministic policy filters run before semantic ranking, and approval/revocation is re-validated at every invocation.

## 2. Authoritative knowledge and vector databases
- **Azure AI Search (Vector / Hybrid RAG Indexes):** Preferred vector backend for authoritative BC.Gov web content, legislation, rules, and fee schedules (do **not** duplicate all knowledge vectors into Cosmos DB). Uses **Shared Private Link** indexers via Managed Identity; any MRL dimension truncation or vector compression must pass retrieval evaluation before rollout.
- **Topology progression (Start Small → Provincial Scale):**
  - *3-domain prototype & initial Zone 1 pilot:* One Zone 1 AI Search service with a capability index plus separate Courts, Housing, and Benefits knowledge indexes.
  - *Cross-zone & high-volume scale:* Separate AI Search **services** across trust zones (Zone 2/3); split within Zone 1 to dedicated domain Search services before hitting S1's 50-index/indexer cap (~20 domains with 2× aliases).
- **Strict zone partitioning & pre-retrieval authorization:** Zone 2 (authenticated citizen) and Zone 3 (internal/Protected B) use **physically separate Azure AI Search services**. Zone 2 search is wrapped by a **deterministic APIM/MCP search proxy** that extracts the verified citizen `sub` from the RFC 8693 token and injects an immutable server-side OData filter (`citizen_id eq '<verified_sub>'`) **before** vector retrieval—never relying on `AgentIdentity` or LLM-generated filters (OWASP LLM08 / LLM02).
- **Embedding & content freshness lifecycle:** Every indexed chunk tracks `source_id`, `source_version`, `chunk_id`, `content_hash`, `effective_from`, `expires_at`, `embedding_model`, `dimensions`, `chunking_version`, and `index_release`. Embedding/chunking upgrades build a new index release, pass retrieval evals, switch via index alias, and keep the prior release for rollback; expired high-impact guidance fails closed.
- **Zero-Base64 binary pattern:** Never pass large PDFs, `.xdp` forms, or images as Base64 strings through LLM tool-call payloads; store/serve documents via server-side catalog codes and ephemeral download URLs.

## 3. Versioned instructions, contracts, and ingestion hygiene
- **Azure Storage (Blob) + GitOps CI/CD:** Stores versioned, asymmetrically signed `AGENT.md`, `SKILL.md`, and JSON input/output schemas (Security Key Vault HSM; SHA-256 digest inside signature). Caller wrappers verify signatures **in-process** via pinned public keys and the monotonic revocation list before injecting instructions into agent context.
- **Second-order prompt injection & Markdown/YAML hygiene:** Treat all RAG documents, PDF/CMS extractors, legacy MCP tool outputs, and tickets as untrusted data, never instructions (OWASP LLM01). Apply `yaml.safe_load`, Unicode/hidden-comment/PDF-annotation sanitization, and Prompt Shields `documents` inspection across **all** RAG indexers and MCP tool responses; sanitize rendered Markdown output by disabling raw HTML passthrough, stripping image embeds (`![]()`), and restricting links strictly to **`https://*.gov.bc.ca` / `*.bc.ca`** (ban `http:`).

## 4. Session, task, and escalation state (Single Source of Truth)
- **Conversation state:** on ACA Plan B (today) the MAF app owns session state and keeps routine turns stateless; if Foundry Agent Service is adopted it owns conversation/thread state (with Zone 1 short ephemeral TTL and **Zero Data Retention / Modified Abuse Monitoring opt-out** in Canada Central).
- **BC-owned Task & Idempotency Store (Cosmos DB in Stage 2+):** Owns only BC-owned task state and `operation_id` idempotency records (`/task_id` partition key, separate accounts per zone).
- **Zone 1 vs. Zone 2 Escalation:** Zone 1 uses deep-link routes and a citizen-carried summary with opaque reference IDs (no unconsented PII in Service Bus). Zone 2+ uses **Azure Service Bus** with minimized typed handoffs after explicit citizen consent.

## 5. Governance, identity, and telemetry data
- **Microsoft Entra ID / Entra Agent ID:** Stores one **Agent Identity Blueprint** per trust zone, distinct `AgentIdentity` registrations per published domain agent, and short-lived OAuth/OIDC tokens (plus Entra External ID / BCSC claims in Zone 2).
- **Microsoft Agent 365 & Purview:** Out-of-band enterprise inventory, ownership, risk posture, and compliance metadata (deferred to `WP-06` pending FOIPPA s.30.1 Entra-geo residency and anonymous-agent licensing validation).
- **Azure Monitor / App Insights (OpenTelemetry):** Distributed W3C traces, routing evaluation metrics, and latency/cost telemetry in Canada Central (pseudonymous IDs only; no raw citizen text).
