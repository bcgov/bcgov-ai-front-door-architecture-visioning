# WP-01B: Small Claims V2 MAF Reference Specialist & ACA-to-Foundry Portability

- **TOGAF ADM:** Phase C / D *(Reference Specialist Implementation & Runtime Portability)*
- **Parent Plan:** [implementation-plan.md](../implementation-plan.md) • [work-packages/README.md](README.md)
- **Empirical & Research Basis:**
  - [BC Gov ALZ & AI Services Hub Experiment (Nov 2026)](../research/alz-ai-hub-experiment-2026-11.md)
  - [Microsoft Agent Framework (MAF) Deep Dive (Nov 2026)](../research/microsoft-agent-framework-maf.md)
  - [Microsoft Foundry Hosted Agents Deep Dive (Nov 2026)](../research/foundry-hosted-agents-deep-dive.md)
  - [Microsoft Decision 1.1 Routing & Hybrid Gating Research (Nov 2026)](../research/microsoft-decision-1-1-routing.md)

## Purpose

Refactor the proven V1 Small Claims Azure Container App prototype (`small-claims-agent-app` in `JAG-CSO-Assistant`) into a **V2 Microsoft Agent Framework (MAF 1.0) compliant reference specialist** that runs immediately on **ACA Plan B** in the BC Gov Azure Landing Zone while proving adapter-only portability to **Foundry Hosted Agents**, **A2A v1.0** federation, and **Microsoft Decision 1.1** hybrid turn gating.

## Scope

1. **Three-Layer MAF 1.0 Portability Architecture (`core/`, `clients/`, `hosts/`)**
   - **`core/` (Framework-Pure Agent, Skills & Workflow):**
     - Replace manual prompt concatenation and raw HTTP calls with a **MAF 1.0 (Python)** agent using `FileAgentSkillsProvider` (`AIContextProvider`) over the existing `agent/notice-of-claim-intake-agent.md` and `agent/skills/*/SKILL.md` artifacts (structured so a Signed-Blob `AIContextProvider` with Key Vault verification + `<= 60s` revocation drops in for `WP-03`).
     - Wrap intake turns in a deterministic MAF **`WorkflowBuilder`** graph: statutory/step validation (`$5,000` CRT vs. `$35,000` Small Claims) → swappable **`TurnGate` node** (rule-based today; drop-in **Decision 1.1** `/providers/microsoft/v1/systemone` later to classify deterministic code/tools vs. LLM clarification vs. human escalation) → MAF `AgentExecutor` only when needed.
     - Add MAF middleware enforcing OpenTelemetry with `enable_sensitive_data=False` (zero message-body/PII logging), HTTP 429 retry, and graceful fallback to scripted guidance on `AssistantUnavailable`.
   - **`clients/` (Swappable Model & Gate Adapter Seam):**
     - Wire MAF's **`AzureOpenAIChatClient`** against the private BC Gov AI Services Hub `/openai/v1/chat/completions` endpoint so V2 runs immediately without waiting for Hub `/openai/v1/responses` or `ai_agent.enabled` changes.
     - Keep `AzureOpenAIResponsesClient` and a Decision 1.1 `/systemone` `TurnGate` adapter behind the same client boundary for zero-rewrite upgrades once `WP-01A` clears.
   - **`hosts/` (Dual-Mode Hosting: ACA Today + Foundry & A2A Ready):**
     - **ACA Host (default):** Preserve backward-compatible `POST /api/chat`, deterministic `POST /api/render`, `GET /health`, `GET /bcgovhealthcheck` (`200`), and the BC Sans React UI on the existing private Container App (`internal_load_balancer_enabled = true`, `ingress.external_enabled = true`).
     - **A2A v1.0 Endpoint (Spike-Ready):** Expose a signed/static `agent-card.json` and MAF `A2AExecutor` endpoint so the `WP-02` BC.Gov Front Door can discover and delegate to Small Claims as a live federated specialist.
     - **Foundry Hosted Agent Entrypoint:** Include a minimal `hosts/foundry_server.py` (`azure-ai-agentserver-agentframework` on port `8088`) proving the same `core/` container image can run as a Foundry Hosted Agent once `WP-01A` unblocks private ACR + VNet injection.
2. **Container & ALZ Operational Hygiene**
   - Pin exact MAF and A2A package versions in `requirements.txt` and verify `hadolint` + `trivy` container scans and private ACR import.
   - Fail startup with `RuntimeError` when AI is enabled but required configuration/credentials are missing; deterministic-only mode must be explicit. Runtime optional-model outages may degrade to scripted guidance while the service remains usable.
   - Keep existing `pytest` API/UI contract tests green using mocked MAF clients.

## Exit Criteria

- V2 MAF-compliant Small Claims container deploys in-place to the TEST ALZ Container App with zero UI/API contract regressions and `/bcgovhealthcheck` returning `200` in both AI-enabled and degraded scripted modes.
- `core/` contains zero FastAPI, ACA, or Foundry server imports (verified by unit tests against mocked `OpenAIChatCompletionClient` and `TurnGate`).
- `hosts/foundry_server.py` and A2A v1.0 `agent-card.json` / task route pass local smoke validation, proving adapter-only portability for `WP-02`.
- OpenTelemetry traces emit span/token metadata with zero prompt or citizen-message bodies (`enable_sensitive_data=False`).

## Empirical Implementation Notes (Nov 2026 — `JAG-CSO-Assistant` `feat/small-claims-v2-maf`)

Implemented and locally verified (`20/20` `pytest`, `0` `flake8` findings, `5/5` `check_maf_conformance.py`, `0` errors/warnings from `authoring-skills/audit_skill.py`), plus reusable skill `plugins/jag-azure-platform/.apm/skills/building-maf-agents/`:

- **GA package split:** `agent-framework-azure-ai` stopped at `1.0.0rc6`; superseded at 1.0 GA by `agent-framework-core==1.26.0` + `agent-framework-openai==1.18.2` (and `agent-framework-foundry==1.16.2`). Use `OpenAIChatCompletionClient` (in `agent-framework-openai`) with `base_url` + `api-key`/`Ocp-Apim-Subscription-Key` for Hub `/chat/completions`; `OpenAIChatClient` targets `/responses`.
- **1.0 GA Skills API:** Pre-GA `FileAgentSkillsProvider` evolved into `SkillsProvider(FileSkillsSource(...))` exported directly from `agent_framework` (`ContextProvider`).
- **Pre-release protocol adapters:** `agent-framework-a2a` (`1.0.0b261112`) and `azure-ai-agentserver-agentframework` (`1.0.0b17`) remain pre-release; isolated in `requirements-foundry.in` so the core ACA Plan B `requirements.txt` stays 100% GA.
- **Lockfile verified (2026-11-22):** `requirements.in` keeps floors (`>=1.0,<2`); `requirements.txt` pins `agent-framework-core==1.26.0` and `agent-framework-openai==1.18.2`, confirming the figures above come from the tested app, not Learn (Learn publishes no versions).
- **Foundry and A2A hosts are adapters, not proven deployments:** `foundry_server.py` states it is not used by the ACA deployment; `a2a_host.py` is gated by `A2A_ENABLED` and handles JSON-RPC `message/send`. Microsoft Learn now documents hosted-agent A2A as v1.0 `SendMessage` (header `A2A-Version: 1.0`, single-turn, Responses-only) and the prerelease `agent-framework-foundry-hosting` package. Follow-ups: align the A2A method and card, and decide between `agent-framework-foundry-hosting` and `azure-ai-agentserver-agentframework`. See [hosting profiles §2.2](../architecture/technologies/hosting-profiles-aca-vs-foundry.md).
- **Deployment & live verification (Completed Nov 2026):** Merged to `main` (`bcgov-c/JAG-CSO-Assistant#29`, merge commit `ae3f738`), deployed in-place to the TEST ALZ Container App via `deploy-small-claims-agent.yml` (`environment: test`, `action: apply`), and verified live over the Bastion/jumpbox tunnel (`localhost:9001`):
  - `GET /.well-known/agent-card.json` → `404 {"detail":"A2A federation is disabled"}` (confirming V2 `a2a_host.py` safely gated behind `A2A_ENABLED`).
  - `POST /api/chat` (`"My claim is for $45,000"`) → `200 OK` deterministic `$35,000` cap reply from `TurnGateExecutor` in **`0.144s`** (0 LLM calls).

## 2026-11-24 acceptance amendment

Historical observations above remain evidence of the paths exercised, not production certification. [ADR-017](../adrs/README.md#adr-017-deterministic-enforcement-bounded-execution-and-explicit-approvals) requires parity tests for each enabled host, a mandatory rule gate before any classifier, strict typed output validation, bounded execution, and scoped script approval. Follow the [current application boundary](../architecture/application-architecture.md#4-mandatory-maf-runtime-boundaries) rather than pre-GA package/type names in the original scope. Security remediation remains tracked in the Justice reviews.

## Stage 3 sequencing and acceptance amendment

Consume WP-01C G1a secured templates and G1c Small Claims fixes before reference-specialist acceptance. The [unified register](README.md#unified-exit-gate-and-ownership-register--stage-3-synthesis) requires actual A2A v1.0 negotiation, caller authentication, result schema, complete bounds and host parity. Legacy `message/send`, a health 200 or an import-only optional host test cannot close this package. WP-03A privacy/negative tests accompany implementation; Foundry stays disabled until WP-01A proves its route. This package does not precede and block the security fixes on which it depends.
