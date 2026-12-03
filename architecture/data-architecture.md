# Data architecture (TOGAF Phase C — Data)

Defines where every data asset lives, how vector databases and registries are partitioned by trust zone, and how runtime data stays separate from governance telemetry. See [data-architecture.mmd](../diagrams/data-architecture.mmd).

## 1. Runtime capability registry (Discovery data)
- **Stage 0–1 (Git → Asymmetrically Signed Blob Bundle → Azure AI Search):** Domains author manifests in Git; the central CI/CD pipeline compiles, asymmetrically signs (Security Key Vault HSM; SHA-256 digest inside signature), and publishes immutable release bundles to Blob Storage and a single Zone 1 **Azure AI Search (Capability Index)**, alongside a short-TTL (`<= 30s`) monotonic signed **revocation list** (`crl_seq`, `expires_at <= 60s`).
- **Stage 2+ (Azure Cosmos DB):** Added when dynamic health/approval state requires a database, using container-specific partition keys (`/domain_id` for registry, `/task_id` for tasks—separate Cosmos accounts per zone, no redundant `trust_zone` key) and explicit **tombstones** for deletions.
- **Key rule:** Discovery data never grants authorization; deterministic policy filters run before semantic ranking, and approval/revocation is re-validated at every invocation.
- **Projection and freshness rules (informed by the nr-ai-form tenant-profile cache review):** The Search index is a rebuildable discovery projection, never execution authority; each projection identifies the admitted release, content digest and source revision. Cache entries keep the original successful-read timestamp across any derived cache, so rebuilding from a stale entry cannot extend its lifetime. Stale descriptive metadata may support discovery only while current control checks (approval, revocation, zone) pass; unknown, invalid, deleted, revoked or expired control records deny invocation. Keep capability releases, tenant/channel configuration and approval/revocation records as separate schemas. The `/domain_id` partition key stays until access-pattern measurements justify a change; a tenant-id key like nr-ai-form's `clientId` is not automatically suitable for federated capabilities.

## 2. Authoritative knowledge and vector databases
- **Foundry IQ (formerly Azure AI Search; Vector / Hybrid RAG Indexes):** Preferred vector backend for authoritative BC.Gov web content, legislation, rules, and fee schedules (do **not** duplicate all knowledge vectors into Cosmos DB). Uses **Shared Private Link** indexers via Managed Identity; any MRL dimension truncation or vector compression must pass retrieval evaluation before rollout. The Foundry IQ rename does not require resource or API changes; see the [technology profile](technologies/foundry-iq-azure-ai-search.md) for agentic retrieval, regional availability, and Web Knowledge Source data-boundary constraints.
- **Topology progression (Start Small → Provincial Scale):**
  - *Secure federated capability prototype & initial Zone 1 pilot:* One Zone 1 AI Search service with a capability index plus separate indexes for the evidence-selected services. Small Claims is the seed; Housing and Benefits are illustrative candidates, not committed index sets.
  - *Cross-zone & high-volume scale:* Separate AI Search **services** across trust zones (Zone 2/3); split within Zone 1 to dedicated domain Search services before hitting S1's 50-index/indexer cap (~20 domains with 2× aliases).
- **Strict zone partitioning & pre-retrieval authorization:** Zone 2 (authenticated citizen) and Zone 3 (internal/Protected B) use **physically separate Azure AI Search services**. Zone 2 search is wrapped by a **deterministic APIM/MCP search proxy** that uses the approved Zone 2 identity adapter to resolve a tenant/issuer-qualified citizen identifier and injects an escaped, immutable server-side subject/purpose filter **before** vector retrieval—never relying on `AgentIdentity` or LLM-generated filters (OWASP LLM08 / LLM02).
- **Embedding & content freshness lifecycle:** Every indexed chunk tracks `source_id`, `source_version`, `chunk_id`, `content_hash`, `effective_from`, `expires_at`, `embedding_model`, `dimensions`, `chunking_version`, and `index_release`. Embedding/chunking upgrades build a new index release, pass retrieval evals, switch via index alias, and keep the prior release for rollback; expired high-impact guidance fails closed.
- **Zero-Base64 binary pattern:** Never pass large PDFs, `.xdp` forms, or images as Base64 strings through LLM tool-call payloads; store/serve documents via server-side catalog codes and ephemeral download URLs.

## 3. Versioned instructions, contracts, and ingestion hygiene
- **Azure Storage (Blob) + GitOps CI/CD:** Stores versioned, asymmetrically signed `AGENT.md`, `SKILL.md`, and JSON input/output schemas (Security Key Vault HSM; SHA-256 digest inside signature). Caller wrappers verify signatures **in-process** via pinned public keys and the monotonic revocation list before injecting instructions into agent context.
- **Second-order prompt injection & Markdown/YAML hygiene:** Treat all RAG documents, PDF/CMS extractors, legacy MCP tool outputs, and tickets as untrusted data, never instructions (OWASP LLM01). Apply `yaml.safe_load`, Unicode/hidden-comment/PDF-annotation sanitization, and Prompt Shields `documents` inspection across **all** RAG indexers and MCP tool responses; sanitize rendered Markdown output by disabling raw HTML passthrough, stripping image embeds (`![]()`), and restricting links strictly to **`https://*.gov.bc.ca` / `*.bc.ca`** (ban `http:`).

## 4. Session, task, and escalation state (Single Source of Truth)
- **Conversation state:** on ACA Plan B (today) the MAF app owns session state and keeps routine turns stateless; if Foundry Agent Service is adopted it owns conversation/thread state (only after conversation retention, deletion and model abuse-monitoring settings are approved; no blanket zero-retention claim).
- **Separate purposes:** configuration cache, conversation state, durable task state and replay/idempotency records are distinct decisions. Do not add Redis (used by nr-ai-form for 14-day conversation history) unless a measured latency or concurrency need and an approved retention model exist; Cosmos remains the planned durable store. Any persisted history requires subject/capability isolation, absolute expiry, and tested restore/deletion behaviour (retention and recovery objectives are open: Q11/Q12, SVR-12).
- **BC-owned Task & Idempotency Store (Cosmos DB in Stage 2+):** Owns only BC-owned task state and `operation_id` idempotency records (`/task_id` partition key, separate accounts per zone).
- **Zone 1 vs. Zone 2 Escalation:** Zone 1 uses deep-link routes and a citizen-carried summary with opaque reference IDs (no unconsented PII in Service Bus). Zone 2+ uses **Azure Service Bus** with minimized typed handoffs after explicit citizen consent.

## 5. Governance, identity, and telemetry data
- **Microsoft Entra ID / Entra Agent ID:** Stores one **Agent Identity Blueprint** per trust zone, distinct `AgentIdentity` registrations per published domain agent, and short-lived OAuth/OIDC tokens (plus Entra External ID / BCSC claims in Zone 2).
- **Microsoft Agent 365 & Purview:** Out-of-band enterprise inventory, ownership, risk posture, and compliance metadata (deferred to `WP-06` pending FOIPPA/PIA and tenant-geography residency and anonymous-agent licensing validation).
- **Azure Monitor / App Insights (OpenTelemetry):** Distributed W3C traces, routing evaluation metrics, and latency/cost telemetry in Canada Central (pseudonymous IDs only; no raw citizen text).

## 6. Authority, publication and governance synchronization

| Asset | Authoritative owner/store | Derived copy and failure behavior |
|---|---|---|
| Capability definition and schema | Domain owner; reviewed Git release and signed Blob bundle | AI Search is a rebuildable discovery projection, never an authorization ledger |
| Approval, revocation and current version | Platform security/publisher; signed control records in Stage 0–1, Cosmos DB control records in Stage 2+ | Re-check before execution; stale, conflicting or unavailable control state denies invocation even if Search returns the capability |
| Case/document records | Ministry system-of-record custodian | No provincial case-data lake or transcript replication. Retrieve only through authorized narrow APIs |
| Agent inventory | Governance owner; Agent 365 inventory mapped to capability ID and Entra identity | Asynchronous reconciliation only. Agent 365 outage must not stall an already authorized request; local expiry and revocation still apply |

Publish an immutable release identifier, schema version, content digest and approved zone together; index only after signature and schema checks. Use conditional version updates and tombstones for withdrawal; retain a rollback release but never roll back a revocation sequence. Stage 2 Cosmos DB partitioning must also prove transactional scope for idempotency and task updates; cross-partition atomicity must not be assumed. Reconciliation alerts on missing/stale inventory, failed publication or conflicting versions. Governance-originated suspension becomes a signed local revocation before it affects runtime; it is not a per-turn Agent 365 query.

## 7. Personal-information minimization contract

1. Bound input size before parsing/extraction, normalize supported UTF-8 safely, and classify fields by purpose. Preserve names/diacritics in authorized business records; sanitization must not silently change legal facts.
2. Keep names, dates of birth, personal health numbers, addresses, court file numbers, filenames and document text out of general routing/model payloads. Prefer a narrow fact such as claim category over the source document.
3. Redact the complete bounded text **before** truncation, chunking, summarization or embedding; apply the same policy to tool snippets, nested fields and exception paths. Redaction is risk reduction, not proof of anonymization. Failed/uncertain redaction blocks AI egress and offers deterministic guidance or an authorized human channel.
4. Use a versioned, protocol-aware egress schema for chat `messages`, Responses `input`, A2A metadata and MCP results. Never globally disable Hub PII controls to make `/responses` work. Retain exact citizen form fields in the authorized deterministic workflow, outside LLM context.
5. No raw transcripts, identity tokens or personal documents in capability indexes, skill bundles, Agent Cards or Agent 365 exports. Download references are opaque, short-lived and authorized at retrieval; possession of an ID alone grants no access.

## 7a. Document-processing data contract

Applies when a capability processes scanned or uploaded forms (see `contracts-v0.md` §3b and `TECH-024`).
1. **References, not bytes.** Front Door and its agents pass opaque document references and task identifiers. The document, OCR output and extracted fields stay in the processing platform's storage under its group or tenant boundary. Extracted values reach an LLM context only through the platform's own reviewed pipeline, never through Front Door routing payloads.
2. **Result provenance.** Each result records engine, model version, prompt and schema version, per-field confidence and the review policy applied. Results stay untrusted until the policy is satisfied.
3. **Retention is the platform's declared setting.** The owner states what each retention job deletes and keeps (document, OCR output, review history, benchmark ground truth, workflow history) and the schedule it follows. Front Door records only the reference and outcome unless the custodian's records schedule says otherwise.
4. **Residency of the model deployment** is evidence the platform owner supplies. A managed extraction service running on a customer-chosen model inherits that model's regional limits.
5. **Metering is per tenant.** Cost is attributed by ministry or group using a versioned rate file. Cap behaviour (block before start) is a platform setting, and Front Door treats a cap block as `budget_exceeded`.

## 8. Lifecycle, audit and FinOps

Proposed Zone 1 default: request-local memory only, released on completion/cancellation; no conversation checkpoint or prompt cache containing personal data. Provider-side retention/abuse monitoring is a separate release gate, not implied by local deletion. Zone 2/3 case records and generated artifacts follow the custodian's approved records schedule; TTLs apply only where consistent with that schedule and legal holds. Cover caches, indexes, temporary files, queues, dead-letter queues, backups and restored copies in deletion/correction tests. Records retention values and recovery objectives remain unknown until assigned by the owners.

Allowlisted telemetry: capability/version, zone, route/reason code, policy version, random correlation identifier, latency, retry count, input/output token counts, model deployment identifier, usage source and rate-card version. Exclude prompts, answers, tool arguments/results, URLs with query data, filenames, raw `sub`, tokens and exception text. Pseudonymous identifiers remain controlled data; short-lived keyed correlation belongs in a restricted audit store, not unrestricted FinOps metrics. Bound metric cardinality and aggregate costs by ministry/capability; label estimated cost and reconcile against actual Azure/Hub billing. Security audit failure blocks consequential writes; ordinary metrics export failure uses a bounded metadata buffer and must not trigger body logging.

Agent 365 export stays disabled pending field-level review and tenancy/licensing approval. Microsoft documents tenant-geography storage, possible US replication of some service-generated identifiers for non-EU tenants, and platform-specific sharing controls. Do not infer Canadian residency from the ACA region or enable default SDK export without inspecting it. [Agent 365 Azure-agent data handling](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/data-residency-protection-compliance-azure-agents).

## 9. DAS-121 physical data alignment

For ministry PostgreSQL stores, retain the existing DAS-121 mapping: class-word columns (`_id`, `_cd`, `_tm`, `_amt`, etc.), 2–4 letter entity aliases, explicit PK/FK/UK/CK and index names, code-table foreign keys, timezone-aware timestamps and fixed-point `Numeric(18,6)` costs. Justice audit partitions follow the April–March fiscal year with a default partition. [Justice data standards](../../JAG-CSO-Assistant/docs/agent-guidance/data-architecture-standards.md) govern the local implementation; legacy SQL Server DDL must never be applied to PostgreSQL.

Protocol JSON names and Cosmos partition keys remain stable wire contracts, mapped explicitly to physical columns rather than renamed to resemble relational schemas. Validate ownership, classification, retention and key/index choices independently for each store.

## 3a. Output encoding profile

SVR-02/11 applies to citizen and staff rendering, exports and generated documents. DOM sinks use `textContent` or context-specific escaping; reviewed Markdown sanitization forbids raw HTML, script URLs and unapproved destinations. Content Security Policy is defence in depth, not a substitute for escaping. Staff consoles apply the same controls; citizen-carried summaries are untrusted assertions, not verified facts or signed attestations.

CSV exports use a field allowlist, proper CSV quoting and spreadsheet-formula neutralization including leading whitespace/control-character cases before `=`, `+`, `-` or `@`. XFA/XDP mutation uses a bounded XML parser with external entities/network access disabled, data-only caller values and server-owned script/XHTML templates; compare script elements with the approved template. Download names are normalized, stripped of CR/LF and encoded for `Content-Disposition` per RFC 6266. P1-09–12 and P3-01 provide hostile-input fixtures. Signatures establish provenance, not rendering safety.
