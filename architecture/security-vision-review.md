# Security vision review — BC Government AI Front Door target architecture

**Review date:** 2026-11-24 · **Reviewer role:** Principal Cloud, AI and Application Security Architect (agent-assisted, documentation and static-evidence review) · **Status:** Proposed findings for architecture-owner triage; no enterprise approval or certification is implied.

**Scope:** The Stage 1 hardened target ([hardening changelog](architecture-hardening-changelog.md)), the [vision](../01-vision.md), [current architecture](../02-architecture.md), [principles](../06-architecture-principles.md), [MVP](../05-mvp-three-domains.md), [open questions Q7–Q13](../04-open-questions.md#2026-11-24-hardening-decisions-and-release-evidence), [ADR-001–018](../adrs/README.md), the four BDAT views, [contracts-v0](contracts-v0.md), [ACA Plan B pattern](patterns/aca-maf-plan-b-deployment.md), [Know → Decide → Reason](patterns/know-decide-reason-pattern.md), [technology profiles](technologies/README.md), [the deployment diagram](../diagrams/aca-maf-plan-b-alz-deployment.mmd), [trust-boundary diagram](../diagrams/trust-boundaries.mmd) and [`contracts/*.yaml`](../contracts/README.md). Implementation evidence comes from the six Justice POC reviews indexed in [`JAG-CSO-Assistant/docs/reviews/security-index.md`](../../JAG-CSO-Assistant/docs/reviews/security-index.md).

**Companion documents:** the domain bridge [front-door-vision-security-review.md](../../JAG-CSO-Assistant/docs/reviews/front-door-vision-security-review.md) and the [architecture hardening implementation plan](../../JAG-CSO-Assistant/docs/reviews/architecture-hardening-implementation-plan.md).

**Evidence conventions:** **Verified** means read in the named file at this revision. **Inferred** means a conclusion drawn from static evidence that runtime evidence has not confirmed. **Unknown** means no document or file in either repository establishes the fact. No Azure tenant, endpoint, identity or model route was probed.

---

## 1. Executive assessment

The Stage 1 amendments fix the main structural weakness of the earlier vision. Earlier documents treated TEST connectivity and Microsoft platform capability as if they were security controls. [ADR-016](../adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity), [ADR-017](../adrs/README.md#adr-017-deterministic-enforcement-bounded-execution-and-explicit-approvals) and [ADR-018](../adrs/README.md#adr-018-minimized-data-contracts-and-asynchronous-governance) now separate three things:

- the evidence required for production admission;
- the controls the application owns, as distinct from what the MAF framework provides;
- runtime authority, as distinct from discovery projections and governance exports.

Every critical and high POC finding class (public unauthenticated Container Apps Environments (CAEs), `--insecure` proxies, fail-open `PASS`, pre-truncation redaction gaps, unpinned delivery) now maps to an explicit target control and release evidence. See [technology §6](technology-architecture.md#6-transport-secrets-database-and-delivery-controls), the [application failure matrix](application-architecture.md#6-fail-safe-degradation-and-execution-controls) and [data §7](data-architecture.md#7-personal-information-minimization-contract).

**Overall judgement:** The target is **directionally sound and materially more defensible** than the POC estate. It is **not yet complete enough to be a security baseline for a real-citizen pilot**. Fifteen residual gaps remain (§5): five High, nine Medium and one Low. Most fall in four areas the Stage 1 pass did not reach:

1. **Federated trust in artifacts.** There is a single central signer, but domains own recursive registries. There is also no profile for domain-issued attestations, such as the Justice PD-72 validation token.
2. **Return-path trust.** The inbound handoff is typed and bounded. Specialist results, MCP results and human-staff summaries flowing back toward models and user interfaces have no normative contract.
3. **Zone-to-landing-zone mapping for ministry teams.** The target puts Zone 3 in a dedicated subscription. The Justice domain runs Zone 2 and Zone 3 POC workloads in one Project Set. Zone 3's low-code channels (Copilot Studio, Power Apps) have no private-path design.
4. **Operational resilience and lifecycle of the fail-closed controls themselves.** Revocation-list availability, Key Vault expiry versus fail-closed startup, WORM fallback versus retracting wrong guidance, and detection engineering are not covered.

**Recommendation:** Run a **targeted Stage 2 architecture pass**, not a rewrite. Add ADR-019 to ADR-022 (§7) and amend contracts-v0 §§2–4 and §9. Correct the trust-boundary diagram drift. Do this before `WP-02` closes, because the gateway/identity proof should test the amended contracts, not the current ones.

---

## 2. What Stage 1 got right (retain)

| Control area | Stage 1 position | Why it holds up |
|---|---|---|
| Admission vs connectivity | ADR-016; [ACA pattern §3](patterns/aca-maf-plan-b-deployment.md#3-health-fallback-and-release-gates) release-evidence list | Prevents "the probe returned 200" from becoming an approval artifact |
| Ingress semantics | [Technology §5](technology-architecture.md#5-production-topology-and-identity-enforcement-2026-11-24) separates `internal_load_balancer_enabled`, environment public access and app `external_enabled` | Directly addresses the Justice Form Builder exposure (Binder `SEC-001`) and the reuse of the plugin template (Plugin `SEC-004`) |
| Identity separation | Deployment, image-pull, runtime and logical agent identities are distinct. Authorization uses the exact `oid`, never blueprint-wide. Client-supplied identity headers are stripped | Removes the spoofable-header class (maf-test-bench `X-Bench-Caller`) at the architecture level |
| Fail-safe compliance mapping | [Application §4](application-architecture.md#4-mandatory-maf-runtime-boundaries) and the failure matrix: an unexecuted AI check is `SKIPPED`, never `PASS`. Orchestration outcomes stay separate from Justice status codes | Matches the Justice four-status invariant and Binder `SEC-010` |
| Structured output | Strict Pydantic (`extra="forbid"`, bounded fields, finite confidence, complete unique rule set). Malformed output means unavailable | Correctly states that MAF structured output is a mechanism, not a guarantee |
| Skill approval split | [Application §5](application-architecture.md#5-skill-and-tool-approval-boundary): read pre-authorization is narrow. `run_skill_script` is disabled in Zone 1. No `all_tools_auto_approval_rule`. Tool-name collision called out | Addresses Small Claims `SEC-007` and the transitive skill-exfiltration chain |
| Bounded execution | [Contracts-v0 §7](contracts-v0.md#7-bounded-request-and-execution-profile): 64 KiB, 8,000/2,000 characters, depth/model/tool budgets, a single aggregate retry budget, server-minted deadline | Closes the unbounded A2A and MCP classes (Small Claims `SEC-004`, maf-test-bench `SEC-003`) |
| MCP authorization | [Contracts-v0 §8](contracts-v0.md#8-mcp-authorization-and-approval-profile): per-`tools/call` authorization. A session ID is not a credential. The backend re-checks the resource. Direct-backend bypass is tested | Aligns with [Microsoft APIM MCP guidance](https://learn.microsoft.com/en-us/azure/api-management/secure-mcp-servers) that gateway token validation is not backend authorization |
| Minimization | [Data §7](data-architecture.md#7-personal-information-minimization-contract): redact before truncation. Failed redaction blocks AI egress. Protocol-aware egress schema. Never disable Hub PII controls globally | Addresses Binder `SEC-011` and the Hub `/responses` rewrite failure mode |
| Residency honesty | FOIPPA s.30.1 recorded as repealed. Global/DataZone does not equal Canadian processing. Agent 365 geography is separate | Avoids a false compliance claim. Keeps Canadian processing as a design constraint pending privacy/legal determination |
| Publication honesty | [Contracts-v0 §9](contracts-v0.md#9-existing-yaml-publication-compatibility): a YAML parse proves syntax only. `approved` labels are self-assertions. TEST URLs cannot become production routes | Correctly quarantines the Justice manifests |

---

## 3. Lens assessment

### 3.1 Lens 1 — Three-zone trust boundary enforcement

| Requirement | Target status | Evidence | Residual |
|---|---|---|---|
| Zones enforced outside prompts | **Specified** | [Principle 4](../06-architecture-principles.md#4-separate-discovery-from-authorization-enforce-trust-boundaries-outside-prompts), ADR-004/005, [02-architecture §Trust boundaries](../02-architecture.md#trust-boundaries) | None at the principle level |
| One Entra Agent Identity Blueprint per zone; exact `oid` authorization | **Specified, unproven** | Technology §5; Q8 | Blueprint inheritance and actual claims are Unknown until `WP-02`. Q5 and Q8 overlap; keep one evidence record |
| No spoofable headers | **Specified** | Technology §5: "Strip client-supplied identity headers" | No conformance rule yet enforces this in app code. See the [implementation plan](../../JAG-CSO-Assistant/docs/reviews/architecture-hardening-implementation-plan.md) Phase 3 |
| No unauthenticated public CAE | **Specified** | ADR-016; [ACA pattern §1](patterns/aca-maf-plan-b-deployment.md#1-target-deployment-path) | Three POC Terraform stacks still set `external_enabled = true` without gateway authentication (Verified: `apps/small-claims-agent-app/infrastructure/main.tf:88`, `apps/maf-test-bench/infrastructure/main.tf:89`, `apps/court-binder-assistant-app/infrastructure/terraform-document-creation/main.tf:115`). The first two sit on an internal environment, which is acceptable only behind authenticated APIM. The third is on a public environment |
| Zone 3 physical separation | **Specified for the provincial platform** | Technology §2: "Zone 3 … dedicated Azure Subscription and Spoke VNet" | **Gap SVR-04:** no rule for a ministry Project Set that hosts more than one zone |
| Zone 2 citizen delegation | **Gated** | ADR-015; Q8; `WP-05` | Correctly deferred. `diagrams/trust-boundaries.mmd` still labels the Zone 2 blueprint "OBO Mode" (**SVR-09**) |
| Zone 3 low-code channels | **Not specified** | ADR-009 restricts Copilot Studio to Zone 3 but gives no network or identity path | **Gap SVR-05** |

### 3.2 Lens 2 — Federated discovery and protocol security

| Requirement | Target status | Residual |
|---|---|---|
| Manifest integrity | ECDSA-signed release bundles in an HSM, pinned public keys, monotonic CRL (ADR-012, contracts-v0 §4) | **SVR-01:** the signing hierarchy for federated domain registries is undefined. The signature binds `trust_zone`, but nothing says *who may sign which zone for which namespace* |
| Agent Card authenticity | "A signed Agent Card describes an endpoint but does not authenticate a caller" (contracts-v0 §7) | Which card is authoritative is unstated: the registry-signed card or the card a running app serves. The Justice binder app serves an unsigned, dynamically built card at `/.well-known/agent-card.json` that lists BI endpoints (Verified: `JAG-CSO-Assistant/apps/court-binder-assistant-app/backend/bc_court_assistant/service/main.py:94-142`). Folded into **SVR-01** |
| A2A caller authentication | Audience-bound Entra tokens; exact principal and scope (contracts-v0 §7) | Adequate as specified |
| A2A payload bounds | contracts-v0 §7 | Adequate as specified. Return-path bounds exist (64 KiB tool result) but no result *schema* (**SVR-02**) |
| Inbound envelope stripping | contracts-v0 §2 Ingress Stripping Rule | Adequate |
| Transitive prompt injection | Inbound: `citizen_goal_summary` is delimited untrusted data. Prompt Shields `documents` cover RAG chunks and MCP text ([application §2](application-architecture.md#2-orchestration-and-specialist-agents)) | **SVR-02:** specialist A2A results returned to the Front Door, results relayed to external agents, and human-escalation summaries have no normative untrusted-data contract or rendering rule |
| MCP least privilege | contracts-v0 §8 | Adequate. Per-tool authorization depends on a policy service whose owner and design are **Unknown** (§8 says "application/policy-service responsibilities") |
| Domain attestations | Not addressed | **SVR-03** |

### 3.3 Lens 3 — Data residency, FOIPPA / Protected B and privacy

The Stage 1 data view is strong. Residual issues are operational, not conceptual:

- **Telemetry:** `enable_sensitive_data=False` is required and correctly described as insufficient on its own ([observability profile](technologies/azure-monitor-opentelemetry-observability.md)). Canary tests are required. **Inferred gap:** no document names the logger namespaces that must be sanitized. maf-test-bench `SEC-005` shows a real miss: only four logger families are filtered, and `mcp`, `a2a`, `fastapi` and `uvicorn` are omitted. The conformance tooling should enforce an allowlist of exporters and handlers, not a denylist of loggers.
- **Model processing:** Q9 is correctly a gate before real citizen input. The observed Hub deployments are `GlobalStandard` ([Hub profile](technologies/bc-gov-ai-services-hub.md)). Until Q9 closes, every POC that sends real text to the Hub is outside the target. Synthetic-only must be enforced in configuration, not by convention.
- **BI/CSV and FinOps:** [Data §8](data-architecture.md#8-lifecycle-audit-and-finops) lists allowlisted fields. Formula-injection-safe CSV encoding is an output-encoding concern and is not mentioned. Binder `SEC-007` shows BI exports are a real surface. Folded into **SVR-11**.
- **Human escalation:** Zone 1 citizen-carried summaries avoid Service Bus PII, which is correct. The staff surface that *receives* the summary is not covered by any rendering or sanitization rule (**SVR-11**).

### 3.4 Lens 4 — Azure Landing Zone and supply-chain hardening

[Technology §6](technology-architecture.md#6-transport-secrets-database-and-delivery-controls) is the most complete section in the target. It covers verified TLS and SSH, Entra-only PostgreSQL with `verify-full`, fail-closed Key Vault, digest-pinned private ACR, SHA-pinned Actions with scoped OIDC, and a private runner and state. Residuals:

- **SVR-15:** Key Vault secrets must carry an expiry date (`Enforce-GR-KeyVault`), and the target requires a startup `RuntimeError` when a critical secret is missing or expired. Without automated rotation ahead of expiry, a policy-compliant secret causes a scheduled outage. The architecture needs a rotation SLO, an expiry alert lead time and an overlap (dual-key) window.
- **SVR-07:** The authentication model for the shared Hub is unspecified. POC clients use static subscription keys. maf-test-bench duplicates one key across `Authorization`, `api-key` and `Ocp-Apim-Subscription-Key` (Verified: `JAG-CSO-Assistant/apps/maf-test-bench/backend/app/clients/hub_chat_client.py:89`).
- **Private runner:** Required by the target. **Verified gap in the Justice implementation:** every Justice deploy workflow runs on GitHub-hosted `ubuntu-24.04`, and `deploy-bastion.yml` temporarily enables public access on the Terraform state account. See the [domain bridge](../../JAG-CSO-Assistant/docs/reviews/front-door-vision-security-review.md#4-new-findings-from-this-review). This is an implementation gap, but it shows the target needs a **transitional pattern**: how a team without a private runner reaches private state without a public toggle (for example, through Bastion or jumpbox automation or a platform-provided runner). Without one, teams repeat the workaround that ADR-016 prohibits. Folded into **SVR-12**.

### 3.5 Lens 5 — LLM and application output resilience

Specified adequately: fail-safe defaults, strict schemas, budgets, `SKIPPED` semantics, and no model repair of authorization or compliance results. Residuals:

- **Output encoding is only partly specified.** Data §3 covers Markdown sanitization and link allowlisting for model output. It does not cover non-Markdown outputs that the target ecosystem produces or relays: DOM rendering in BFFs and staff consoles, CSV/BI exports, generated document formats (XFA/XDP/PDF with embedded script), and `Content-Disposition` filenames. Binder `SEC-004`, `SEC-005`, `SEC-006` and `SEC-007` show each one exists. **SVR-11** proposes a single output-encoding profile.
- **Attestations must encode coverage.** A successful validation attestation is withheld when mandatory evidence is incomplete ([application §4](application-architecture.md#4-mandatory-maf-runtime-boundaries)). No contract defines how a downstream consumer such as CSO can tell which rules ran. See **SVR-03**.

---

## 4. Architecture-level STRIDE

Ratings are for the **target as specified**, assuming every Stage 1 control is implemented. Residual H/M/L reflects the gaps in §5. *Spec* means the control is specified and only needs implementing.

| Element / flow | S | T | R | I | D | E | Dominant residual threat → gap |
|---|---|---|---|---|---|---|---|
| Edge (AFD/App Gateway WAF) → zone APIM | L | L | M | M | M | L | Edge PoP processing and log scrubbing (open question); Tier A cache-key poisoning (SVR-10) |
| APIM → private ACA backend | L | L | M | L | L | L | Bypass denial is spec'd and needs a test; detection of bypass attempts is undefined (SVR-13) |
| Front Door orchestrator (MAF on ACA) | L | M | M | M | M | L | Return-path injection from specialist results (SVR-02) |
| Registry publication and signing pipeline | **M** | **M** | M | L | L | **H** | A compromised domain publisher could sign beyond its namespace or zone (SVR-01) |
| Revocation list / control state | L | L | L | L | **H** | L | A fail-closed CRL outage denies all dispatch platform-wide (SVR-12) |
| A2A delegation (Front Door → domain → leaf) | L | M | M | M | L | M | Unschematized results; `visited_capabilities` is caller-asserted (SVR-02) |
| MCP via APIM → tools | L | L | M | M | M | M | Owner and design of the per-tool policy service are Unknown (SVR-14) |
| Shared AI Services Hub | M | L | M | **H** | M | L | Non-Canadian inference (Q9); static shared keys and cross-ministry quota starvation (SVR-07) |
| Zone 2 data (Search proxy, Cosmos, PostgreSQL) | L* | L | M | M | L | L | *Gated by ADR-015 and WP-05; subject filter specified in data §2 |
| Zone 3 authoring (Copilot Studio / Power Apps → API) | **H** | M | M | M | L | M | No private path or connector-auth design (SVR-05) |
| Domain attestations consumed by systems of record | **H** | **H** | M | L | L | M | Symmetric/unscoped tokens are forgeable by any verifier and silent on coverage (SVR-03) |
| Human escalation (summary → staff surface) | M | **M** | M | M | L | L | Citizen-carried summary tampering; staff-console XSS (SVR-11) |
| Static fallback (WORM) | L | L | L | L | L | L | Integrity is strong, but retracting wrong guidance is blocked (SVR-08) |
| Governance export (Agent 365) | L | L | L | M | L | L | Correctly gated (Q13, WP-06) |
| CI/CD and operator path | M | M | M | L | L | **H** | Transitional private-state access pattern missing (SVR-12); detection undefined (SVR-13) |
| Developer harnesses (test bench, local Front Door) | **H** | M | M | M | M | **H** | No classification or deployment prohibition (SVR-06) |

---

## 5. Residual gaps

Severity reflects impact if the gap persists into a real-citizen pilot.

| ID | Severity | Gap | Evidence | Proposed resolution | Owner (role) |
|---|---|---|---|---|---|
| **SVR-01** | **High** | **Federated signing hierarchy and authoritative Agent Card are undefined.** ADR-002 lets domains own recursive registries. ADR-012 and contracts-v0 §4 describe one HSM signer with pinned keys. Nothing states whether domains sign child manifests, how a delegated key is limited to a namespace (`justice.courts.*`) and a *maximum* trust zone, how key compromise is contained, or which Agent Card (registry-signed or app-served) is authoritative | `adrs/README.md` ADR-002, ADR-012; `contracts-v0.md` §4; Justice app-served card (Verified, §3.2) | **ADR-019:** a central root key; per-domain delegated signing keys whose certificate or claims constrain namespace, maximum zone and capability kinds; the publisher rejects out-of-scope signatures; an append-only publication transparency log; the registry-signed Agent Card is authoritative and app-served cards are informational and must match the signed digest | Provincial contract owner, platform security |
| **SVR-02** | **High** | **No return-path contract.** Contracts-v0 §2 types the inbound envelope. §3 lists outcome codes but no result *schema*. Specialist results re-enter a Front Door model or UI, relay to external agents (ADR-013), and feed human summaries as free text. The Justice POC Front Door concatenates raw reply text (Verified: `JAG-CSO-Assistant/apps/front-door-agent-app/backend/app/core/handoff.py` `extract_reply_text`) | `contracts-v0.md` §§2–3; ADR-013 | Amend contracts-v0 with **§3a, a result envelope**: typed `outcome`, a bounded `citizen_display_text` that is never fed to a caller model as instructions, `provenance[]`, `required_disclaimer_ref` and `escalation`. The caller treats all result text as untrusted data. Prompt Shields `documents` run on the return path. External relay strips internal metadata. Publication requires an `outputSchema` | Provincial contract owner |
| **SVR-03** | **High** | **No domain attestation profile.** Domain services issue artifacts that systems of record or citizens rely on, such as the PD-72 validation token for CSO filing. The Justice token is HMAC-SHA256 without `iss`, `aud`, `kid`, subject binding or rule coverage, and `/verify-token` accepts a missing document hash (Verified: `JAG-CSO-Assistant/apps/court-binder-assistant-app/backend/bc_court_assistant/service/token_service.py`, `main.py` `/verify-token` `sha256: str = Query(None)`). A symmetric key means any verifier can forge | Not covered by any ADR or contracts-v0 section | **ADR-020:** asymmetric JWS/COSE (Key Vault HSM, `kid`, rotation). Mandatory `iss`, `aud`, `sub` (opaque submitter or matter reference), `iat`/`exp`/`jti`, `doc_sha256`, `rule_set` and version, plus `evaluated[]` and `skipped[]` rule identifiers. No success attestation when a mandatory rule is `SKIPPED`. Verifier-side revocation. Stays separate from the four status codes | Justice domain security; CSO system owner |
| **SVR-04** | **High** | **Zone-to-subscription mapping for ministry Project Sets.** Technology §2 requires a dedicated Zone 3 subscription and spoke. Justice POCs place Zone 2 (`pd72-binder-validator`) and Zone 3 (`form-revision-studio`) in the same `c21249` test Project Set. Both manifest endpoints share the `happysea-603162f1` CAE domain suffix (Verified: `JAG-CSO-Assistant/contracts/*.capability.yaml`), which suggests one environment or at least a shared Project Set (Inferred). One `/24` per Project Set (technology §2) makes multi-zone Project Sets likely for every ministry | `technology-architecture.md` §2; Justice manifests | **ADR-021:** either require one Project Set per zone, or define the minimum co-hosting separation (separate CAE, subnet with NSG, Key Vault, identities, APIM product, Search service, Log Analytics access scope) and the evidence that proves no routing between them. Record this in the architecture registry | Platform network owner, ministry security |
| **SVR-05** | **High** | **Zone 3 low-code channel path is undefined.** ADR-009 restricts Copilot Studio to Zone 3. The Justice form-authoring manifest lists `copilot-studio` and `power-apps` channels with a Swagger connector (Verified: `JAG-CSO-Assistant/contracts/court-form-builder.capability.yaml`). There is no design for how Power Platform reaches a private ACA/APIM backend, how the connector authenticates (OAuth with Entra versus API key), or which Power Platform DLP policy applies. The POC's public Form Builder ingress likely exists to serve this channel (Inferred) | ADR-009; technology §2 | Add a Zone 3 pattern: Power Platform VNet support or an on-premises data gateway to a private APIM; Entra OAuth connector with user delegation; role/object authorization and author/reviewer/publisher separation ([business view](business-architecture.md#service-accountability-and-release-boundaries-2026-11-24)); environment DLP. Confirm availability for BC Gov tenants (**Unknown**) | Zone 3 platform owner, Power Platform admin |
| **SVR-06** | Medium | **Developer and learning harnesses are unclassified.** maf-test-bench has its own ACA Terraform with `external_enabled = true` and no `auth_config`. front-door-agent-app controls a container runtime socket next to a Hub API key. Neither is a capability, but both can carry real keys and be deployed | Justice reviews maf-test-bench `SEC-001`, front-door-agent-app `SEC-001`–`SEC-003` | Add a principle-level rule: harnesses are synthetic-only and loopback-bound locally. If deployed, they run behind the same authenticated private ingress and use a separate non-production Hub credential with a low quota. They are never registered in the runtime registry | Platform security |
| **SVR-07** | Medium | **Shared Hub credential and quota model.** The Hub is the sole model gateway (Hub profile), but workload authentication to it, credential rotation and per-ministry quota isolation are unspecified. Static keys are shared across apps and headers | Hub profile; maf-test-bench `SEC-008` | Per-workload Hub credentials in Key Vault with expiry and rotation (or Entra/managed identity if the Hub supports it, **Unknown**), sent in exactly one header. Per-workload TPM quotas so one ministry or harness cannot starve another. Track under `WP-01A` | Hub owner, platform security |
| **SVR-08** | Medium | **WORM static fallback vs retraction.** Technology §1 makes the fallback WORM-locked. Immutable storage blocks deleting or overwriting wrong legal guidance or a compromised page during an incident | `technology-architecture.md` §1 | Version-level immutability for content objects plus a separately signed, mutable "current release" pointer and CRL. Retraction means publishing a new signed pointer. Test the procedure | Platform owner, domain content owner |
| **SVR-09** | Medium | **Diagram and document drift.** `diagrams/trust-boundaries.mmd` still shows Zone 1 "Public Front Door — Foundry" and a Zone 2 blueprint in "OBO Mode". This contradicts ADR-014/016 (ACA baseline) and ADR-015 (OBO unproven). The file was not in the Stage 1 change set. `00-start-here.md` §Current target still lists "OBO delegation" as a capability of Entra Agent ID | `diagrams/trust-boundaries.mmd`; `00-start-here.md` line 43 | Update both. Add a drift check (diagram node labels vs ADR status) to WP-01 publication validation | Architecture owner |
| **SVR-10** | Medium | **Edge cache-key and Tier A response integrity.** Edge caching of Tier A structured responses is specified (technology §4). Cache-key normalization and header-variance poisoning are not, and neither is whether cached responses carry a signature or provenance digest that external agents can verify | `technology-architecture.md` §§4, 7 | Define the cache key (path plus allowlisted query parameters only), ignore unkeyed headers, sign cached Tier A payloads with the static-fallback release key, and add a poisoning test case | Edge owner |
| **SVR-11** | Medium | **No output-encoding profile beyond Markdown.** No rules cover DOM rendering (BFF and staff consoles), CSV/BI, generated document formats (XFA/XDP/PDF script), filenames or headers, or citizen-carried summary tampering | Data §3; Binder `SEC-004`–`SEC-007` | Add a data §3a **output encoding profile**: `textContent` or contextual escaping, strict CSP, CSV formula neutralization, XFA script/XHTML allowlist with XML-safe mutation, RFC 6266 filename encoding, staff-console rendering identical to citizen rendering, and citizen-carried summaries treated as citizen assertions | Provincial contract owner |
| **SVR-12** | Medium | **Availability and lifecycle of fail-closed controls.** (a) CRL `expires_at <= 60s` with fail-closed dispatch makes CRL storage a platform-wide single point of failure, and multi-region CRL distribution is unspecified. (b) Records retention, RTO and RPO are Unknown (data §8). (c) Database HA and geo-backup expectations for domain stores are unstated. The Justice PostgreSQL Terraform sets backup retention only and declares no HA block (Verified: `JAG-CSO-Assistant/apps/court-binder-assistant-app/infrastructure/terraform/postgresql.tf`). (d) No transitional private-state pattern for teams without a private runner. (e) Stateful POC stores kept in process memory (Form Builder `GENERATED_ARTIFACTS` with `min_replicas = 0`, `max_replicas = 3`) break under scale-out and scale-to-zero | Contracts-v0 §4; data §8; technology §§6–7 | Add a resilience annex: dual-region CRL with a bounded grace period for *read-only Zone 1* guidance only, never for writes or tools; per-store RTO/RPO and backup/HA decisions recorded in the registry; a "no in-process state for anything a second request depends on" rule; a platform-endorsed Bastion/jumpbox state-access pattern with no public toggle | Platform owner, records officer |
| **SVR-13** | Medium | **Detection engineering is undefined.** Defender, Purview and Monitor are named, but no detection use cases exist. Examples: auth failures and direct-backend probes, CRL or revocation hits, budget-exhaustion spikes, Prompt Shields detections, Tier B signature failures, anomalous `tools/call` patterns, CI OIDC token use outside expected workflows. Incident playbooks do not distinguish revoking a capability, disabling an `AgentIdentity` and rotating a signing key | `02-architecture.md` §5; technology §3 | Add a security-operations annex: detection catalogue mapped to the body-free telemetry allowlist (data §8) and a containment playbook per artifact type | Security operations |
| **SVR-14** | Medium | **Policy decision point is unowned.** Contracts-v0 §8 assigns object authorization, approval persistence, revocation caching and global budget accounting to "application/policy-service responsibilities". Whether a shared policy service exists (and who runs it), or whether each domain implements its own, is Unknown. This drives cost, consistency and audit | `contracts-v0.md` §8 | Decide per stage, central vs per-domain policy decision point (PDP), in an ADR (fold into ADR-022). Stage 1 Zone 1 read-only can be per-domain; Zone 2 writes need a shared, audited decision log | Provincial contract owner |
| **SVR-15** | Low | **Key Vault expiry vs fail-closed startup.** Covered in §3.4 | Technology §6; `Enforce-GR-KeyVault` | Rotation automation with lead-time alerts and dual-key overlap. Readiness reports "secret expiring" before failure | Platform security |

---

## 6. Open-question and contract gaps

| Item | Observation | Recommendation |
|---|---|---|
| Q5 vs Q8 | Both ask for actual AgentIdentity claims (Stage 0 spike and Stage 1 gate) | Merge evidence into one record and reference it from both |
| Q7 | Tier B relies on mTLS and RFC 9421 but gives no replay window, nonce store or key-registration lifecycle for external platforms | Add replay-window and `client_id` revocation evidence to Q7 |
| Q9 | Covers inference geography and retention. Does not cover **embedding** model geography for indexing citizen-adjacent content | Extend Q9 to embeddings and Document Intelligence |
| Q11 | Names records officers but not **legal-hold propagation** to caches, indexes and model-provider stores | Add legal-hold propagation evidence |
| Q12 | Covers supply chain. Does not include **skill-bundle script** provenance (`run_skill_script` digests) | Add script digest and sandbox evidence |
| New Q14 | Federated signing delegation (SVR-01) | Add |
| New Q15 | Domain attestation consumers and CSO verification (SVR-03) | Add |
| New Q16 | Zone 3 low-code private path availability for BC Gov tenants (SVR-05) | Add |
| `contracts/capability-manifest.template.yaml` | No `trustZone`, `requiredDisclaimerRef`, `adviceBoundaryTriggers` or `outputSchema` as required fields; `endpoint: agent://…` is ambiguous | Template must match the §9 mapping so new authors cannot omit them |
| `contracts/handoff-envelope.example.yaml` | Carries `identity` and `consent` blocks in an authoring shape that resembles caller-supplied identity | Annotate as "server-minted only; rejected from external callers" per contracts-v0 §2 |

---

## 7. Recommended Stage 2 architecture pass

**Needed:** yes, targeted. Proposed changes, all documentation-only:

1. **ADR-019** Federated publisher trust and authoritative Agent Card (SVR-01).
2. **ADR-020** Domain-issued attestation profile (SVR-03).
3. **ADR-021** Zone co-hosting within ministry Project Sets, plus the Zone 3 low-code private path (SVR-04, SVR-05).
4. **ADR-022** Policy decision point ownership and decision logging (SVR-14).
5. **Contracts-v0** §3a result envelope (SVR-02), §8 note on the PDP, §9 template alignment.
6. **Data architecture** §3a output encoding profile (SVR-11).
7. **Technology architecture** resilience annex (SVR-08, SVR-12, SVR-15) and security-operations annex (SVR-13). Shared Hub credential and quota model under WP-01A (SVR-07).
8. **Principles/AGENTS** rule on harness classification (SVR-06).
9. **Diagrams** to fix the trust-boundary drift (SVR-09). Add a cache-key rule (SVR-10).
10. **Open questions** Q14–Q16 and the amendments in §6.

Sequence: complete items 1–5 before `WP-02` closes. Items 6–10 can run alongside Justice Phase 2 implementation.

---

## 8. Verification performed and limits

- Read every document listed under Scope at this working-tree revision. Stage 1 changes are uncommitted in this repository's working tree (`git status`: 24 modified files plus the new changelog).
- Spot-checked implementation evidence in `JAG-CSO-Assistant` only where a gap depended on it. Each spot check is cited inline. This is not a fresh code audit.
- No YAML was modified. No Azure, GitHub or Hub endpoint was contacted. All platform claims marked Unknown remain unverified.
- This review changes no `apps/` or `plugins/` files in either repository.
