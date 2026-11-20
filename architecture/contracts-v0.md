# Architecture Contracts v0 (Normative Pre-Spike Specification)

Single normative contract referenced by `ADR-001` through `ADR-015` and the Stage 0 compatibility spike.

## 1. Capability Manifest Schema v0
- **Required fields:** `id`, `version`, `kind` (`a2a_v1` | `deterministic_api` | `web_form_redirect` | `authoritative_content` | `human_service`), `trust_zone` (`zone_1_public` | `zone_2_citizen` | `zone_3_employee`), `supported_intents`, `exclusions`, `deterministic_filters` (jurisdiction, claim_type, amount_range, effective_from), `legal_information_only` (boolean), `required_disclaimer_ref`, `advice_boundary_triggers`, `owner`, `approval_state`, `health_endpoint`, `escalation_route`.
- **Rule:** Statutory thresholds (e.g., CRT claim categories vs. Small Claims `$5,001–$35,000` vs. RTB `<= $35,000`) live in versioned rule data (`claim_type x exclusions x jurisdiction x amount x effective_from`), never hardcoded in prose or prompts.

## 2. Unified A2A Execution & Handoff Envelope (A2A Extension)
Carried in A2A message/task metadata (`https://bcgov.ca/extensions/front-door-envelope/v0`):
- **Ingress Stripping Rule:** Edge APIM and Front Door MUST reject or strip **all** inbound `front-door-envelope/v0` metadata from external callers; internal envelopes are minted solely server-side at the Front Door.
- **Context:** `intent`, `citizen_goal_summary` (length-bounded, delimited untrusted data), `verified_facts`, `provenance`, `consent_ref`, `identity_assurance` (`none` | `bcsc_loa2` | `bcsc_loa3` | `idir` — `idir` rejected on Zone 1/2 paths).
- **Execution budget:** `task_id`, `correlation_id` (W3C `traceparent`), `operation_id` (idempotency key), `deadline_utc`, `max_depth` (`<= 2` LLM hops), `remaining_tool_calls`, `token_budget`, `visited_capabilities`.
- **Enforcement:** Caller Hosted/ACA Orchestrator decrements depth/budget; leaf Prompt Agents do not delegate onward; APIM validates headers, `Mcp-Session-Id` binding, and tool quotas.

## 3. Result & Outcome Taxonomy
Every agent/tool invocation returns one terminal or interactive state mapped to RFC 9457 `ProblemDetails` on errors:
- `completed` | `needs_clarification` | `escalated` | `refused_policy` | `refused_advice_boundary` | `budget_exceeded` | `dependency_failed` | `revoked`
- Successful responses include provenance (`source_id`, `source_version`, `effective_from`) and `required_disclaimer_ref` when `legal_information_only: true`.

## 4. Skill-Loader & Revocation Contract (No Serial LLM Hop)
- **Pre-loaded in-process verification:** To avoid an extra serial LLM round-trip and Key Vault `verify` API throttling, the Front Door / domain wrapper pre-loads `SKILL.md` for the selected capability, verifies its **Key Vault asymmetric JWS/COSE signature** (ECDSA P-256/P-384, SHA-256 digest inside signature, pinned verification public key) **in-process**, and checks a short-TTL (`<= 30s`) signed revocation list carrying monotonic `crl_seq` and `expires_at <= 60s`.
- **Every-hop APIM enforcement:** APIM additionally enforces revocation checks (`<= 15s` refresh) on **every `/mcp` (read and write) and `/a2a` invocation**, and active Foundry threads/snapshots touching a revoked `(capability_id, version)` terminate immediately (`revoked`).
- **Fail-closed:** If signature verification fails or the revocation store is unreachable/stale, skill loading, A2A dispatch, and MCP tools fail closed, while the independent WORM-locked static fallback site serves public guidance.

## 5. Stage 0 Spike Go/No-Go Matrix (`Q1–Q6`)

| ID | Spike Question | Plan B (If No) |
|---|---|---|
| `Q1` | Do Foundry Hosted Agents run on BYO VNet in Canada Central under Landing Zone policy? | Run the same MAF container on **Azure Container Apps** Dedicated Workload Profile in the spoke (`ADR-014`). |
| `Q2` | Can Prompt Agents expose/consume A2A, and do budget/trace headers survive to APIM? | Specialists become Hosted/MAF containers; Prompt Agents remain leaf-only. |
| `Q3` | Which APIM tier provides `/mcp` (with `payloadBytes=0` streaming) + AFD Private Link + schema validation in spoke? | Select verified APIM tier/SKU; adjust per-zone cost model. |
| `Q4` | Are Regional-only models, PTU spillover, Prompt Shields (with S0 uplift >= 500 RPS), Groundedness, and Task Adherence available in Canada Central? | Enforce Regional-only via Azure Policy; adjust guardrail placement / fail-closed deterministic fallback. |
| `Q5` | What exact `AgentIdentity`/blueprint claims does APIM see per domain? | Align `ADR-005` to Foundry's observed identity model. |
| `Q6` | Does the measured PE + subnet IP footprint (incl. Private ACR + Foundry standard-setup PEs) fit one `/24`? | File second `/24` Project Set service request before Stage 1 pilot. |

## 6. Stage 1 Pilot Service Levels (SLOs)
- **Latency (p95):** Routing `<= 800 ms`, first token `<= 3 s`, full answer `<= 8 s`.
- **Availability & Failover:** Revocation propagation `<= 60 s`; static fallback activation `<= 30 s` (via 10s AFD probes `3/2` + in-app circuit breaker).
- **Quality & Safety:** `> 95%` routing precision with explicit coverage target on 200+ cross-domain evals; **0** unauthorized tool invocations proven via negative APIM tests.
