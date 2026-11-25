# Lessons from bcgov/nr-ai-form (ACA + MAF + A2A)

Status: **Reference evidence, not an approved pattern.** Reviewed read-only from a local, gitignored clone (`temp/repos/nr-ai-form`, commit `ac5ff5d`). Statements below were checked against code unless marked *README-only*. No secrets from the repo are reproduced here.

## What it is

Multi-tenant "AI form assistant" for another ministry: API gateway (WebSocket `/ws`, 8003) → orchestrator (8002) → two A2A-style agents (Conversation + Azure AI Search, 8000; Form Support with step-aware validation + MCP-style tools, 8001). The three run as containers in **one Azure Container App** (agents reached via `localhost`), fronted by Azure Front Door Premium (WAF, Private Link to the ACA environment), with Cosmos DB (tenant profiles), Redis (session state), AI Search, Azure OpenAI, and Terraform/Terragrunt deployed by GitHub Actions OIDC.

## Front end and legacy stack (verified from file listing and CLAUDE.md)

- `ai_bot_frontend/` is a vanilla-JS embeddable assistant (`client.js`, `services.js`, `stepmappers.js`) that every tenant site embeds; it talks to the gateway over WebSocket. One embeddable widget serves both the conversation and form-support agents, which is the shared-UI model in [shared-orchestrator-headless-capabilities.md](../../architecture/patterns/shared-orchestrator-headless-capabilities.md) section 5a. The form agent is step-aware: the frontend maps page steps to form definitions (JSON + Markdown prompt templates, optionally from Blob Storage), so form support needs no per-form UI.
- `backend/` (FastAPI + LangGraph + LangChain, conversational field extraction, validation and follow-up questions) is described in CLAUDE.md as a **first-generation, obsolete** monolith; it shares no code with `agentic_ai_backend/`. It is evidence for the LangGraph alternative to MAF, not a current production path. Verify with the NR team before treating it as live.

## Orchestration (verified)

- `orchestratoragent.py` builds a MAF `WorkflowBuilder` graph: **Dispatcher → fan-out → agent Executors → fan-in → Aggregator** (`add_fan_out_edges` / `add_fan_in_edges`). A conditional single-agent edge short-circuits when only one agent is selected. This is the **Concurrent** pattern in [choosing-agent-orchestration-patterns.md](../../architecture/patterns/choosing-agent-orchestration-patterns.md) with a dispatcher in front.
- The Dispatcher is an LLM intent classifier returning a 0–10 confidence per agent. Agents at or above a threshold (7) are invoked; below it, the single best match is used. Confidence is clamped to 0–10. A skills registry feeds the classifier prompt.
- Each agent is an Executor wrapping an HTTP client with a 30 s timeout; failures are surfaced to the Aggregator as errors rather than silently treated as answers.
- The Aggregator is an LLM step that synthesises one user-facing response and carries the UX behaviour (tone, escalation on repeated failure) — "the product surface" lives in a prompt.
- The orchestration graph has unit tests with stub executors (dispatch thresholds, fallback, dual routing).

**Lesson:** `WorkflowBuilder` plus a classifier dispatcher is an implemented, small shape for the shared-orchestrator pattern ([shared-orchestrator-headless-capabilities.md](../../architecture/patterns/shared-orchestrator-headless-capabilities.md)). Front Door should keep the deterministic-routing option (policy filters, zone checks) *before* or *beside* any LLM classifier, and treat the classifier's choice as a hint, not an authorization decision.

## A2A (verified, divergent from Front Door)

- Agents expose `/.well-known/agent.json`, `/health`, and `POST /invoke` with a custom `InvokeRequest`/`InvokeResponse`. This is an **A2A-inspired custom protocol, not A2A v1.0** (no JSON-RPC `SendMessage`, tasks, or standard agent-card schema). The client is raw `aiohttp`.
- No authentication on agent-to-agent calls is visible; isolation depends on same-container `localhost` networking.

**Lesson:** Front Door's A2A v1.0 + Entra contract ([contracts-v0.md](../../architecture/contracts-v0.md)) is stricter. A same-pod, localhost sidecar topology is a legitimate simplification for tightly coupled agents, but it is not a federation model: cross-ministry agents still need Entra-authenticated A2A v1.0.

## Multi-tenancy and the Cosmos-backed profile registry (verified)

This is a working, ministry-built analogue of our runtime registry (Cosmos DB store of capability/tenant configuration), so it is the most directly reusable part.

- **Store:** `clientprofiles/factory.py` returns a process-wide singleton `CosmosClientProfileStore` (`ClientProfiles` container). Credentials follow a fixed chain: account key for local emulator, otherwise `DefaultAzureCredential` with managed identity in dev/test/prod. TLS verification is relaxed only when an env flag says `localhost`. `clientId` is both document `id` and partition key, so each lookup is an O(1) point read.
- **Typed profile:** a Pydantic `ClientProfile` (`clientId`, `corsOrigins`, `tenantResources` with orchestrator prompt paths and runtime config, `subAgents[]` with `agentType`, `enabled`, `promptPath`, per-agent config). Cosmos system fields are ignored; unknown agent types are rejected. Runtime settings are built and validated into `TenantAgentSettings` with a **config fingerprint** used for cache invalidation.
- **Resilient resolution (`TenantConfigService`):** short lookup timeout (0.5 s), fresh cache (5 min) and stale cache (24 h). A known tenant keeps working through a Cosmos outage on stale config; an unknown tenant is intended to fail closed (see the cross-review corrections below: validation errors may reach the stale fallback, so "invalid always fails closed" is too strong). Profile lookup (cheap, for origin checks) is split from full settings validation (on invocation).
- **Request path:** the gateway resolves the profile before accepting the WebSocket, validates Origin against `corsOrigins`, namespaces sessions `tenant:session`, and forwards a validated tenant-settings payload to the orchestrator, which re-checks that `client_id` matches and refuses direct browser Origins.
- **Onboarding:** a script syncs profile JSON into Cosmos; a PR workflow validates client profiles (`pr-validate-client-profiles.yml`). Adding a tenant is data plus review, not code.

**Lessons for Front Door:**
- Adopt the shape: typed capability/tenant document, point-read by ID, singleton store behind an interface, managed-identity auth, CI-validated onboarding, fingerprint for cache invalidation.
- Adopt the failure semantics (fail closed for unknown, bounded stale for known); they match our "fail closed for identity/authorization/revocation" rule, but revocation must override stale cache for security-relevant fields (a 24 h stale window is too long for a revoked capability).
- Do not copy `Origin` as the tenant gate (browser-enforced, not authentication); derive tenant/zone from Entra/APIM claims, keep Origin as defence in depth.
- The store here holds configuration only; our registry also needs discovery fields (intents, examples, exclusions) and Azure AI Search for retrieval, which this repo does not show.

## Platform / network (verified)

- ACA environment on a delegated subnet, `internal_load_balancer`, Private Endpoint, public access disabled when Front Door Private Link is on; Front Door Premium with WAF managed rules; Cosmos public access off; Search, Redis, Storage, OpenAI each with Private Endpoint variables; Search → Blob/OpenAI via shared private links; Log Analytics diagnostics and Azure Monitor/OpenTelemetry telemetry with attribute sanitising.
- CI: GitHub Actions with OIDC (`id-token: write`), Terraform/Terragrunt, tflint, some actions pinned by SHA, others by tag.

**Lesson:** this is a concrete, ministry-built reference for the ACA-behind-private-networking baseline Front Door assumes. Useful as evidence for WP-01A networking questions: Front Door Private Link to a **managed environment** is supported and needs manual/scripted approval of the connection (the repo scripts that step).

## Security gaps observed (treat as checks, not as endorsed patterns)

| Observation (code) | Front Door stance |
|---|---|
| Azure OpenAI and AI Search authenticate with **API keys** from env/ACA secrets; Search sets `local_authentication_enabled = true` | Require Entra ID/managed identity; disable local auth (aligns with SVR secrets controls) |
| Preview Search API (`2025-11-01-preview`) in the conversation agent | Record as spike/verify dependency per [foundry-iq-azure-ai-search.md](../../architecture/technologies/foundry-iq-azure-ai-search.md) |
| `TODO: sanitize the PII from the user query` in Dispatcher | PII redaction before LLM/telemetry must be an admission gate for Zone 1/2 |
| User text and prior agent output flow into the Aggregator LLM with no visible injection/Content Safety filter | Add Prompt Shields/Content Safety at gateway and aggregation boundary |
| Agents bind `0.0.0.0`, unauthenticated `/invoke` | Require auth even inside a pod if agents are ever split out |
| Chat history stored in Redis and logged at INFO (`logger.info` of history data) | Logging of conversation content is a privacy defect for citizen data |
| TLS verification disabled for local emulator path only (gated by an env flag) | Acceptable locally; must be impossible in deployed environments |
| Obsolete second `backend/` stack remains | Retire dead stacks; they widen the attack surface |

## How to read this note

This is learning material, not a template to copy. NR solved a narrower problem (one ministry's form assistant, several tenants, one runtime) and has implemented code for ideas we have so far only designed. Our architecture and vision go further in areas NR does not attempt: federated multi-ministry ownership, A2A v1.0 and MCP contracts, trust zones enforced by Entra identities, a governance plane separate from the runtime registry, outcome-first discovery, and progressive disclosure. Take the tested mechanics (profile store, resilient lookup, workflow graph, CI-validated onboarding, private-networking Terraform); keep our contracts and boundaries.

## Where this feeds Front Door

- **Patterns:** supports the shared-orchestrator + headless-agents pattern with a concrete `WorkflowBuilder` example; supports "tenant profile as configuration".
- **Technology catalogue:** confirms combos already catalogued (ACA, Foundry IQ/Azure AI Search, Cosmos DB, Front Door/WAF); no new `TECH-` entries are justified by this evidence. Redis for session state is the only unlisted component; add it to the registry only if Front Door decides to adopt it (Cosmos is the current baseline).
- **Open questions:** evidence that a ministry team implemented and configured ACA + Front Door Private Link + MAF (Terraform declares it; deployed state is unverified); it does **not** answer identity-propagation, A2A v1.0 conformance, or Zone 2/3 questions.
- **Follow-up (needs user decision):** whether to ask the NR team about A2A v1.0 migration, Entra-authenticated Search/OpenAI, and PII/Prompt Shields plans.

## Cross-review corrections (Codex gpt-6-astra, read-only source review)

Appended without rewriting the sections above. Source read only; no tests run, no deployment inspected.

- **Graph shape:** the orchestrator uses conditional multi-selection edges, not only a single-agent short-circuit (`orchestratoragent.py:228–306`); the dispatcher validates selected agents against the enabled set (`workflowcomponents/dispatcher.py:160–173`). Classifier confidence is a model output, not authorization.
- **Stale cache:** profile and settings caches are independent, and rebuilding settings from a stale profile can renew timestamps, so the effective stale lifetime can exceed 24 h (`tenant_config.py:94–179`). Validation errors may also reach the broad stale fallback. Copy the typed lookup mechanics, not these semantics.
- **Gateway order:** the WebSocket is accepted before profile and Origin validation (`api_backend_server.py:233–267`); history endpoints tolerate a missing Origin.
- **Cosmos credentials:** key-based access is not restricted to emulator environments (`cosmos_store.py:60–72`).
- **Telemetry:** the sanitizer converts attribute values to primitives; it does not remove PII (`telemetry/azure_monitor_telemetry.py:400–409`). The dispatcher prints classified query content and keeps a PII TODO; the aggregator prints results.
- **Networking:** Private Link is configured in Terraform (`infra/modules/container-apps/main.tf:715–733`). That is configuration, not deployment evidence, and it does not close the programme's APIM chain, backend-bypass, TLS or regional-approval questions (Q3/Q7).
- **Redis:** conversation history defaults to a 14-day TTL (`threadmanagement/redisdbutils.py:48–49`). Session persistence is a separate decision from registry resilience.
