### 1. Executive summary (max 150 words)

The strongest next step is to connect existing controls to every execution path and publish executable contracts—not expand the platform.

**Verified:** the architecture already specifies federation, deterministic admission, revocation, result safety and three UI tiers. Justice implements parts of these controls, but its HTTP discovery/delegation paths bypass available eligibility filters; Small Claims trusts an unsigned caller header for envelope authorization. `SendMessage` and Starlette upgrades already exist, making parts of the supplied baseline outdated.

NR offers useful configuration-store, conditional-routing, embeddable-UI and infrastructure mechanics. Its code does not establish production approval or provincial federation suitability.

Prioritize admission enforcement, authenticated envelopes, independent A2A interoperability tests and manifest projection. Trial shared presentation with bounded chat and eDivorce only.

This was a read-only source review: no files changed, packages installed, tests executed or network calls made. Below, **FD**, **CSO** and **NR** identify the three repository roots; paths are relative to those roots.

### 2. Recommendations for the planned architecture (bcgov-ai-front-door)

**FD-1 — Specify registry records and freshness semantics**  
**Type:** augment · **Priority:** P1

**Evidence — Verified:** FD `architecture/data-architecture.md:5–8,33–42` already separates signed definitions, Search projections and authoritative control state, deferring Cosmos to Stage 2+. NR `agentic_ai_backend/clientprofiles/models.py:137–156` and `cosmos_store.py:78–100` implement typed profiles and partition-key point reads. Its `tenant_config.py:94–129,145–179` has independent profile/settings caches.

**Inferred:** rebuilding settings from a stale profile renews the settings-cache timestamps; the effective stale lifetime can exceed the intended source-age limit.

**Exact targets:** `architecture/data-architecture.md`; `architecture/contracts-v0.md`.

Add separate schemas for capability releases, tenant/channel configuration and approval/revocation records. Keep the existing `/domain_id` partition proposal until access-pattern measurements justify changing it; NR’s `clientId` key is not automatically suitable for federated capabilities.

Draft:

> Search/Foundry IQ contains a rebuildable discovery projection, never execution authority.  
> Each projection identifies the admitted release, content digest and source revision.  
> Cache entries preserve the original successful-read timestamp across derived caches.  
> Stale descriptive metadata may support discovery only while current control checks pass.  
> Unknown, invalid, deleted, revoked or expired control records deny invocation.

This sharpens **Q10/Q14 and SVR-12** without bringing Cosmos forward unnecessarily.

**FD-2 — Define the dispatcher’s executable contract**  
**Type:** augment · **Priority:** P1

**Evidence — Verified:** FD `architecture/application-architecture.md:10` already requires deterministic filtering, bounded shortlisting and at most one specialist per Zone 1/Tier A turn. NR `agentic_ai_backend/agents/orchestrators/orchestratoragent.py:228–306` builds executors from enabled tenant settings, then uses conditional multi-selection. Its dispatcher validates selected agents at `workflowcomponents/dispatcher.py:160–173`.

**Exact targets:** `architecture/patterns/choosing-agent-orchestration-patterns.md`; `architecture/application-architecture.md`.

Specify this order: authenticated caller context → eligibility filters → deterministic match → eligible shortlist → optional classifier → membership recheck → invocation authorization. Define empty shortlist, malformed classifier response, timeout and ambiguity as deterministic outcomes.

NR confidence scores are model outputs, not authorization or calibrated probabilities. Preserve the one-specialist public limit; permit concurrency only for explicitly approved workflows, with one aggregate deadline and defined partial-failure behavior.

**FD-3 — Publish one executable protocol and envelope package**  
**Type:** new · **Priority:** P1

**Evidence — Verified:** FD `architecture/contracts-v0.md:9–37,76,105–111` specifies envelopes and explicitly leaves executable schemas outstanding. CSO `apps/front-door-agent-app/backend/app/core/handoff.py:43–65` emits `SendMessage` but uses a shortened metadata key and budget fields that differ from the normative contract.

**Exact targets:** `architecture/contracts-v0.md`; `contracts/handoff-envelope.example.yaml`; new `contracts/schema/front-door-envelope-v0.schema.json`, `contracts/schema/front-door-result-v0.schema.json` and `contracts/fixtures/`.

Publish strict schemas, canonical extension identifier, transport placement and positive/negative fixtures. Define whether short metadata keys are rejected or handled by an explicitly versioned migration adapter. Separate internal correlation IDs from protocol task/context identifiers.

Require independent SDK interoperability, rather than two custom endpoints agreeing with each other. Cover cards, `supportedInterfaces`, version negotiation, methods, message/result shapes and errors. This supplies concrete **Q10/SVR-02** acceptance evidence.

**FD-4 — Promote the UI sketch into a bounded presentation contract**  
**Type:** augment · **Priority:** P2

**Evidence — Verified:** FD `architecture/patterns/shared-orchestrator-headless-capabilities.md:66–82` already defines three tiers and a manifest `ui` block. `contracts/capability-manifest.template.yaml` does not contain that block. CSO `docs/apps/front-door-agent-app/planning/headless-agents/03-recommendations.md` describes the intended extension as a design sketch.

**Exact targets:** `contracts/capability-manifest.template.yaml`; `architecture/contracts-v0.md`; `architecture/patterns/shared-orchestrator-headless-capabilities.md`.

Define discriminated modes for chat, declarative form and link-out, with immutable definition revision, contract version, required features and approved fallback destination. Resolve schema/submit paths only against admitted endpoints.

Require compatibility checks before collecting answers, domain-side validation, hidden-answer semantics and preservation of uncertain findings. Record who operates the renderer and approves its data path. UI tiers remain presentation choices, not maturity levels.

**FD-5 — Turn identity rules into a route-by-route acceptance matrix**  
**Type:** augment · **Priority:** P1

**Evidence — Verified:** FD `architecture/technology-architecture.md:40–41` already requires verified claims and separate identities. CSO `apps/small-claims-agent-app/backend/app/hosts/a2a_host.py:139–146` checks an optional allowlist against caller-supplied `x-front-door-oid`.

**Exact targets:** `architecture/contracts-v0.md`; `work-packages/README.md`; `04-open-questions.md`.

For each browser, external-agent, internal A2A and MCP route, name the token audience, principal source, policy decision point and backend enforcement point. Add forged-header, missing-allowlist, wrong-zone, wrong-audience and direct-backend tests.

Preserve anonymous public discovery: absence of citizen authentication does not grant a caller internal workload authority. Keep **Q5/Q8** open until actual claims and blueprint permissions are demonstrated; tie implementation evidence to **SVR-14** policy ownership.

**FD-6 — Distinguish Entra-only resource access from unresolved Hub authentication**  
**Type:** modify · **Priority:** P1

**Evidence — Verified:** NR `agentic_ai_backend/agents/conversationagent/conversationagent.py:153–199` uses OpenAI/Search keys; `infra/modules/search/main.tf:9` enables local authentication. FD `architecture/security-vision-review.md:142` explicitly identifies Hub managed-identity support as unknown.

**Exact targets:** `architecture/technology-architecture.md`; `architecture/technologies/foundry-iq-azure-ai-search.md`; `04-open-questions.md`.

Require Entra/RBAC and disabled local authentication for programme-owned Search/OpenAI resources. For the shared Hub, require owner-confirmed authentication, one documented credential header, workload-specific quotas and expiry/rotation evidence. Do not claim Entra-only Hub access is implemented or bypass the Hub to achieve it.

Add startup rejection of deployed emulator/TLS-bypass settings. Retain **SVR-07/Q9/WP-01A** as gates.

**FD-7 — Make privacy and injection controls demonstrable at every boundary**  
**Type:** augment · **Priority:** P1

**Evidence — Verified:** FD `architecture/data-architecture.md:44–58` and `architecture/contracts-v0.md:35–37` already specify minimization and return-path safety. NR dispatcher `workflowcomponents/dispatcher.py:67,139` retains a PII TODO and prints classified query content. Its telemetry sanitizer merely converts attribute values to primitives: `telemetry/azure_monitor_telemetry.py:400–409`.

**Exact targets:** `architecture/technologies/azure-monitor-opentelemetry-observability.md`; `work-packages/README.md`.

Add acceptance fixtures for citizen input, retrieved text, specialist replies and MCP results, including unavailable safety services. Trace only allowlisted event fields: capability/release, decision code, timing, counters and opaque correlation.

Exercise stdout, application logs, exceptions, access logs and span exporters with synthetic privacy canaries. Attribute sanitization is not PII removal; `enable_sensitive_data=False` is not sufficient. This operationalizes **Q9/Q12 and SVR-02/11**.

**FD-8 — Keep session persistence a separate decision from registry resilience**  
**Type:** augment · **Priority:** P2

**Evidence — Verified:** FD `architecture/data-architecture.md:23–26,54` specifies BC-owned task/idempotency state and request-local Zone 1 memory. NR `agentic_ai_backend/agents/orchestrators/threadmanagement/redisdbutils.py:48–49` defaults Redis TTL to 14 days; its orchestrator also persists workflow sessions.

**Exact targets:** `architecture/data-architecture.md`; `architecture/technology-catalog.md`; `architecture/architecture-registry.json`.

Document distinct purposes for configuration cache, conversation state, durable task state and replay/idempotency records. Retain Cosmos as the planned durable store; introduce Redis only after a measured latency/concurrency need and an approved retention model.

Require subject/capability isolation, atomic updates, absolute expiry and restore/deletion behavior. **Human decision:** retention, recovery objectives and whether any persistent conversation history is needed—**Q11/Q12, SVR-12**. Do not add Redis as an adopted technology merely because NR uses it.

**FD-9 — Define one publication pipeline and cross-repository fixtures**  
**Type:** augment · **Priority:** P1

**Evidence — Verified:** FD `architecture/contracts-v0.md:105–111` already requires strict publication schemas. CSO `.github/workflows/pr-validation.yml:154–157` now runs an interim contract validator. NR `.github/workflows/pr-validate-client-profiles.yml:24–28` validates profiles before deployment.

**Exact targets:** `architecture/contracts-v0.md`; `contracts/README.md`; `work-packages/README.md`.

Specify a pinned schema package consumed by both repositories. Validate duplicate keys, unknown nested fields, references, environment bindings, UI compatibility, authoritative card digest and owner approval evidence before signing/indexing.

Use today’s Justice manifests as shared migration fixtures. Record independently whether each item passes syntax, admission policy and interoperability; none alone establishes release approval.

**FD-10 — Correct evidence drift and narrow networking conclusions**  
**Type:** modify · **Priority:** P1

**Evidence — Verified:** FD `research/external/nr-ai-form-lessons.md:16,35–38,52` differs from current NR code. NR’s graph uses multi-selection edges; its gateway accepts the WebSocket before profile/origin validation (`api_backend_server.py:233–267`); Cosmos key selection is not restricted to emulator environments (`clientprofiles/cosmos_store.py:60–72`). Private Link is configured in `infra/modules/container-apps/main.tf:715–733`, but that is not deployment evidence.

**Exact targets:** `research/external/nr-ai-form-lessons.md`; `04-open-questions.md`; `architecture/security-vision-review.md`; `architecture/technology-architecture.md`.

Preserve the earlier note’s provenance and append current-source corrections. Replace “proven/running/shipped” claims unsupported by execution artifacts with “implemented/configured.”

NR sharpens **Q3/Q7** with a concrete ACA managed-environment Private Link example; it does not close the programme’s APIM chain, backend-bypass, TLS or regional approval questions. Annotate older SVR findings as “specified, implementation evidence pending” where later architecture sections already address them.

### 3. Recommendations for the implemented POCs (JAG-CSO-Assistant)

Changes below should preserve the existing `core/clients/hosts` separation, file headers, typed interfaces and pytest conventions.

**CSO-1 — Enforce eligibility in HTTP routes and direct delegation**  
**Type:** modify · **Priority:** P1 · **Small, safe to implement now**

**Evidence — Verified:** `apps/front-door-agent-app/backend/app/core/discovery.py:102–148` implements filters, but `hosts/fastapi_host.py:176` calls `discover()` without them. Direct delegation at `:209–223` checks existence, delegability and health, not approval/zone/revocation.

**Exact targets:** those two files; `apps/front-door-agent-app/backend/tests/test_host.py`; `backend/tests/test_wave1c_security.py`.

Pass server-derived admission context to discovery and recheck it immediately before delegation. Separate explicit local demonstration policy from public admission; current draft entries must not silently become approved. Add route-level tests for draft, wrong-zone, revoked and unhealthy targets, including direct `/api/delegate` calls.

**CSO-2 — Replace header assertions with authenticated principal context**  
**Type:** modify · **Priority:** P1 · **Needs design decision**

**Evidence — Verified:** front-door `hosts/fastapi_host.py:107–118` offers optional shared-bearer authentication, not Entra identity. Small Claims `hosts/a2a_host.py:142–146` trusts `x-front-door-oid`; an empty allowlist skips the check. Binder already has a JWT dependency in `apps/court-binder-assistant-app/backend/bc_court_assistant/service/auth.py:25–69`.

**Exact targets:** both host files; front-door `clients/agent_client.py`; new per-app `hosts/auth.py` adapters.

Agree the workload/gateway token profile, then validate signature, issuer, audience, lifetime and authorized principal. Reject incomplete deployed configuration and forged identity headers. Keep anonymous Zone 1 presentation separate from authenticated internal delegation.

Reuse Binder’s dependency shape only after reviewing its configurable bypass behavior; it is not proof of an approved identity pattern.

**CSO-3 — Finish A2A conformance instead of repeating the method fix**  
**Type:** modify · **Priority:** P1 · **Small, safe to implement now**

**Evidence — Verified:** front-door `core/handoff.py:49` already sends `SendMessage`; `clients/agent_client.py:79` supplies the version header. Small Claims `hosts/a2a_host.py:48–78` still publishes the old card shape, and `:132` allows a missing method. The bench uses SDK `AgentInterface` and `supported_interfaces` in `apps/maf-test-bench/backend/app/hosts/a2a_demo.py:61–85`.

**Exact targets:** the three transport files above; Small Claims `backend/tests/test_api.py`; front-door `backend/tests/test_host.py`; plugin `references/a2a-mcp-and-foundry-hosting.md`.

Pin the local SDK profile, use its card/message/result types and test both client and server against an independent implementation. Reject missing methods and unsupported shapes. Keep legacy `message/send` behind an explicit compatibility profile, without advertising it as v1.0 compliance.

**CSO-4 — Enforce envelopes, bounded transport and idempotency**  
**Type:** modify · **Priority:** P1 · **Needs design decision**

**Evidence — Verified:** Small Claims `hosts/a2a_host.py:139–176` permits absent/incomplete envelopes and caches responses by operation ID alone. Its process-local cache is bounded by count (`:204–207`), not caller, request digest or expiry. Front-door `clients/agent_client.py:25,75–82` uses a 60-second timeout despite a 30-second minted deadline and buffers the response before parsing.

**Exact targets:** those files; front-door `core/handoff.py`; Small Claims `backend/tests/test_wave1c_security.py`.

Adopt FD-3 schemas. Bind operation identity to authenticated caller, capability/version and canonical request digest; reject conflicting reuse. Use deadline-aware transport and incremental request/response byte limits. Reject invalid budget types and unknown fields.

First add deterministic negative tests; select shared atomic storage before claiming cross-replica idempotency. Never treat the current cache as transaction protection.

**CSO-5 — Close optional Foundry gate bypass**  
**Type:** modify · **Priority:** P1 · **Small, safe to implement now**

**Evidence — Verified:** `apps/small-claims-agent-app/backend/app/hosts/foundry_server.py:34–38,49–60` wraps the raw intake agent. `core/workflow.py:60–79,146–162` places deterministic gates in a separate workflow.

**Exact targets:** those files; `backend/tests/test_maf_v2.py`; plugin `references/small-claims-maf-capability-status.md`.

Disable Foundry startup until the adapter demonstrably executes the same gate-bearing workflow. Test rule-only, prohibited and control-character inputs with zero model calls across every enabled host. Update status documentation to distinguish importability, configured wiring and observed execution.

**CSO-6 — Derive the runtime registry from manifests**  
**Type:** augment · **Priority:** P2 · **Needs design decision**

**Evidence — Verified:** front-door `core/registry.py:21–30,127–202` maintains a separate schema, rejects `ui`, and uses `yaml.safe_load` at `:210`. `contracts/schema/validate_contracts.py` already has duplicate-key rejection.

**Exact targets:** `apps/front-door-agent-app/backend/app/core/registry.py`; `registry/agents.yaml`; new `backend/app/core/manifest_projection.py`, `backend/app/clients/registry_store.py`; `backend/tests/test_registry.py`.

Implement a deterministic projection from admitted manifests plus a separate local endpoint/launcher overlay. Keep storage ports in core and I/O in clients. Test duplicate keys, nested unknown fields, identity preservation and environment bindings.

Add a fake-clock registry adapter before Cosmos integration: fresh, stale, deleted, invalid, revoked, timeout and source-age preservation cases. Current control state must override cached descriptions.

**CSO-7 — Trial shared rendering without transferring domain rules**  
**Type:** augment · **Priority:** P2 · **Needs design decision**

**Evidence — Verified:** eDivorce exposes `/api/steps` and `/api/evaluate` in `apps/edivorce-prequalification-app/backend/app/hosts/fastapi_host.py:69–82`; `core/rules.py:152` retains an explicitly unverified finding. The subset recommendation exists in `docs/apps/front-door-agent-app/planning/headless-agents/03-recommendations.md`.

**Exact targets:** front-door `frontend/index.html`; eDivorce `backend/app/hosts/fastapi_host.py`, `core/steps.py`, `core/rules.py`; new `packages/bcgov-theme/`.

Trial tier 1 Small Claims text and tier 2 eDivorce with versioned schemas, unsupported-feature fallback and direct-API validation tests. Preserve `verified=False` and uncertainty in rendering.

Package theme assets locally. Keep Binder, rich Small Claims intake/PDF and the bench in their own interfaces. Approve renderer ownership and sensitive-answer handling before broadening scope.

**CSO-8 — Add optional ranking only after admission wiring**  
**Type:** augment · **Priority:** P2 · **Needs design decision**

**Evidence — Verified:** `apps/front-door-agent-app/backend/app/core/discovery.py:76–99` uses phrase/token overlap; eligibility filtering already exists. NR’s dispatcher restricts classification to enabled executors, but does not implement provincial authorization.

**Exact targets:** that file; new `backend/app/clients/reranker.py`; `backend/tests/test_discovery.py`.

Keep deterministic routing as the default. Pass only eligible capability IDs and minimized descriptions to an optional reranker; reject invented IDs. Timeout, invalid output and low confidence return deterministic clarification. Compare against the existing scorer on a held-out synthetic set before enabling it.

**CSO-9 — Complete telemetry filtering beyond named logger families**  
**Type:** modify · **Priority:** P1 · **Small, safe to implement now**

**Evidence — Verified:** `apps/maf-test-bench/backend/app/core/middleware.py:22–55` expands logger coverage, but arbitrary application messages remain intact; `ALLOWED_OTEL_ATTRIBUTES` does not govern those log messages.

**Exact targets:** that file; `apps/maf-test-bench/backend/tests/test_privacy_canaries.py`; Small Claims `backend/app/core/middleware.py` and `backend/tests/test_privacy_canaries.py`.

Use structured allowlisted event records at export boundaries. Add canaries for application loggers, `uvicorn.error`, later-installed handlers, URL paths/query strings and exceptions. Preserve metadata needed to diagnose failures without exporting text bodies.

**CSO-10 — Reconcile dependency evidence and strengthen existing CI**  
**Type:** modify · **Priority:** P1 · **Small, safe to implement now**

**Evidence — Verified:** all five app requirement files now pin Starlette 1.10.0; bench `requirements.txt:607` contradicts the old 0.50.0 backlog in `docs/apps/maf-test-bench/planning/maf-test-bench-progress.md:87,101`. Current `.github/workflows/pr-validation.yml:154–157` already validates contracts; its validator manually implements only selected schema constraints.

**Exact targets:** those planning notes; `contracts/schema/validate_contracts.py`; `contracts/schema/test_validate_contracts.py`; `.github/workflows/pr-validation.yml`.

Record the lock-file upgrade separately from image rebuild/rescan evidence; do not declare deployed vulnerabilities closed from source pins. Replace partial schema interpretation with complete pinned-schema validation and invalid nested-field fixtures.

Also separate the developer catalog from citizen routes: `apps/front-door-agent-app/registry/agents.yaml:105–143` currently includes the bench. Test that public discovery cannot expose harness entries or lifecycle controls.

### 4. Cross-cutting lessons from nr-ai-form that we should NOT adopt

- **Origin as identity. — Verified:** `NR:agentic_ai_backend/api_backend/api_backend_server.py:253–269` uses caller-provided tenant ID and Origin. History handling at `:340–346,419–427` permits a missing Origin. **Inferred:** namespace separation alone does not establish session ownership. Use authenticated subject/object checks where history is retained.

- **Custom `/invoke` described as standard A2A. — Verified:** `NR:agentic_ai_backend/agents/conversationagent/conversation_agent_a2a_server.py:41–75` exposes custom discovery/invocation without a visible authentication dependency. Its matching raw HTTP client is not independent conformance evidence.

- **A blanket 24-hour stale-authority window. — Verified:** `NR:agentic_ai_backend/clientprofiles/tenant_config.py:73–86,155–169` permits stale fallback. **Inferred:** model-validation errors from the store can enter its broad fallback branch; “invalid always fails closed” is too strong. Copy typed lookup mechanics, not these security semantics.

- **Key-first credentials and environment-flag-only TLS exceptions. — Verified:** `NR:agentic_ai_backend/clientprofiles/factory.py:45–57` and `cosmos_store.py:43–72` allow these paths without independently proving a local endpoint. They need stricter deployment constraints.

- **Conversation logging or primitive conversion presented as privacy sanitization. — Verified:** gateway history logging occurs at `api_backend_server.py:356–412`; aggregator prints results at `workflowcomponents/aggregator.py:233`. Telemetry primitive conversion does not remove sensitive strings.

- **Prompt-only safety or universal aggregation. — Verified:** dispatcher retains the PII TODO; aggregator invokes a model over collected results. **Unknown:** external deployed safety controls. No injection-filter integration was found in the inspected Python paths. Preserve deterministic domain outcomes and provenance rather than requiring another model to rewrite every answer.

- **Terraform declarations as production proof. — Verified:** private endpoints and conditional public-access settings exist in NR infrastructure. **Unknown:** deployed values, approvals and bypass-test results. Its profile-validation workflow also uses tagged actions and unlocked dependency resolution; these are not supply-chain practices to copy.

### 5. Suggested implementation order

1. **Documentation:** FD-10 and CSO-10 evidence corrections; distinguish current code, historical observations and unverified deployments.
2. **Code:** CSO-1, CSO-5 and CSO-9; enforce existing gates, contain the optional host and complete privacy tests.
3. **Documentation:** FD-3/5/9 executable contracts and identity acceptance profile. **Human decision:** contract owner and gateway/workload trust model.
4. **Code:** CSO-2/3/4; authenticated A2A interoperability, strict envelopes and deadline/idempotency behavior.
5. **Documentation then code:** FD-1/2/6/8 and CSO-6/8. **Human decision:** Hub authentication, cache policy, durable-state need and retention.
6. **UI experiment:** FD-4 and CSO-7. **Human decision:** renderer ownership/data path; retain independent domain interfaces.
7. **Later authorized environment validation:** prove Q7/Q8/Q9/Q12 with synthetic traffic, deployed-image scans, private-network negative tests and owner acceptance before citizen data.

### 6. Evidence gaps

- **Unknown — deployment state:** no Azure, container or network inspection occurred. NR Terraform and Justice source do not establish deployed settings or production approval.
- **Unknown — test outcomes:** tests were inspected but not executed. “Everything is mocks” is also unsupported: CSO `apps/maf-test-bench/README.md` and planning records describe live modes/runs, which were not independently reproduced.
- **Unknown — vulnerability closure:** current locks supersede the 0.50.0 source baseline, but deployed-image contents and current advisory status were not checked.
- **Unknown — external platform assertions:** A2A/Microsoft specifications were not fetched. FD `architecture/technologies/foundry-iq-azure-ai-search.md` claims review on **2026-11-25**, later than this session’s date; its provenance and product assertions need correction or verification.
- **Unknown — identity/privacy approvals:** Q7–Q16 remain dependent on platform, identity, privacy, records and service-owner evidence. Source configuration cannot close them.
- **Unknown — complete security coverage:** this was a targeted cross-review, not exhaustive analysis of every Binder workflow, NR form tool or infrastructure module. No claim of repository-wide absence of controls is made.
- **Verified limitation:** credential files and production profile contents were deliberately not reproduced or used to establish secret validity. No credential values, tenant IDs or citizen data appear in this report.