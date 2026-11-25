# Architecture Contracts v0 (Normative Pre-Spike Specification)

Single normative contract referenced by `ADR-001` through `ADR-022` (proposed architecture baseline; executable schemas remain a WP-01 deliverable) and the Stage 0 compatibility spike.

## 1. Capability Manifest Schema v0
- **Required fields:** `id`, `version`, `kind` (`a2a_v1` | `deterministic_api` | `web_form_redirect` | `authoritative_content` | `human_service`), `trust_zone` (`zone_1_public` | `zone_2_citizen` | `zone_3_employee`), `supported_intents`, `exclusions`, `deterministic_filters` (jurisdiction, claim_type, amount_range, effective_from), `legal_information_only` (boolean), `required_disclaimer_ref`, `advice_boundary_triggers`, `owner`, `approval_state`, `health_endpoint`, `escalation_route`.
- **Rule:** Statutory thresholds (e.g., CRT claim categories vs. Small Claims `$5,001–$35,000` vs. RTB `<= $35,000`) live in versioned rule data (`claim_type x exclusions x jurisdiction x amount x effective_from`), never hardcoded in prose or prompts.

## 2. Unified A2A Execution & Handoff Envelope (A2A Extension)
Carried in A2A message/task metadata (`https://bcgov.ca/extensions/front-door-envelope/v0`):
- **Ingress Stripping Rule:** Edge APIM and Front Door MUST reject or strip **all** inbound `front-door-envelope/v0` metadata from external callers; internal envelopes are minted solely server-side at the Front Door.
- **Context:** `intent`, `citizen_goal_summary` (length-bounded, delimited untrusted data), `verified_facts` (source-verified only; citizen assertions stay separately labeled), `provenance`, `consent_ref`, `identity_assurance` (`none` | `bcsc_loa2` | `bcsc_loa3` | `idir` — `idir` rejected on Zone 1/2 paths).
- **Execution budget:** `task_id`, `correlation_id` (opaque request ID), `traceparent` (validated W3C trace context), `operation_id` (idempotency key), `deadline_utc`, `max_depth` (delegation depth, separate from `remaining_model_calls` and the `<= 2` generative-hop cap), `remaining_model_calls`, `remaining_classifier_calls`, `remaining_tool_calls`, `token_budget`, `visited_capabilities`.
- **Enforcement:** Caller Hosted/ACA Orchestrator decrements depth/budget; leaf Prompt Agents do not delegate onward; APIM validates headers, `Mcp-Session-Id` binding, and tool quotas.

## 3. Result & Outcome Taxonomy
Every agent/tool invocation maps its result to one terminal or interactive orchestration outcome; transport-specific errors retain their protocol envelopes (see §7):
- `completed` | `needs_clarification` | `escalated` | `refused_policy` | `refused_advice_boundary` | `budget_exceeded` | `dependency_failed` | `revoked`
- Successful responses include provenance (`source_id`, `source_version`, `effective_from`) and `required_disclaimer_ref` when `legal_information_only: true`.

## 3b. Asynchronous task capability profile (document processing and other long-running work)
Capabilities that cannot answer within the request budget (OCR, extraction, human review) declare `invocation.mode: async-task` and follow one contract, so Front Door integrates once rather than per pipeline:
- **Submit:** returns a `task_id` and an idempotency key. Redelivery of the same key is safe. Payloads carry document references, never document bytes.
- **Status lifecycle:** `accepted` → `running` → `needs_review` → `completed` | `failed`. `needs_review` is a human-in-the-loop state, not an error. Terminal states map to §3 outcomes (`failed` → `dependency_failed`).
- **Result:** a reference plus typed fields with per-field confidence and provenance (engine and model version, prompt and schema version, quality flags). Results are untrusted per §3a. Confidence alone never gates acceptance of a high-stakes field, because generative extraction can fabricate values with high confidence. The result carries a `reviewPolicyRef` (full human review, ensemble disagreement, or cross-field consistency check) that the platform applies before a result is treated as final.
- **Callbacks and polling:** callbacks authenticate with Entra workload identity, not shared secrets. A polling endpoint is the fallback, and missed callbacks are reconciled.
- **Form catalogue:** a form type is registry data (form id, version, extraction profile, rules reference, downstream mapping), not a separate application.

## 3a. Untrusted result envelope

The proposed `front-door-result/v0` schema applies to specialist A2A results, MCP result adapters and human-escalation summaries. WP-01 must publish an executable JSON Schema with unknown properties rejected at every object level and positive/negative fixtures; prose alone does not close Q10.

| Field | Required validation |
|---|---|
| `schema_version` | Exact `front-door-result/v0` |
| `operation_id`, `correlation_id`, `capability_id`, `capability_version` | Required opaque IDs/version; match the authenticated request and admitted registry release; at most 128 characters each |
| `outcome` | Required enum from §3; never a Justice compliance status |
| `citizen_display_text` | Required plain text, at most 8,000 Unicode characters; entire envelope at most 64 KiB decoded UTF-8 before parsing |
| `provenance[]` | At most 50 typed entries, each with `source_id`, `source_version`, `effective_from`; identifiers at most 128 characters, dates ISO 8601; resolve links through admitted source metadata, never model-selected URLs |
| `required_disclaimer_ref` | Required for legal-information capabilities; must match the admitted manifest, not caller assertions |
| `escalation` | Required nullable object; when populated contains an approved `route_ref` (at most 128 characters) and bounded `reason_code` (at most 64); required for `escalated`; no free-form destination or personal data |

All return text is untrusted data, including apparently official specialist replies and citizen-carried summaries. Render with the [output encoding profile](data-architecture.md#3a-output-encoding-profile); never insert it into a system/developer instruction. Where a caller model consumes results, delimit as data and run the approved return-path Prompt Shields `documents` control; unavailable controls use deterministic guidance or human referral. No output text can change routing, grant tool authority or supply a new endpoint. Validate outcome-specific requirements (for example, provenance for `completed`) before rendering. Malformed/oversize results produce a sanitized `dependency_failed`, never a successful attestation.

External relays emit a separate allowlisted public projection (outcome, display text, approved provenance, disclaimer and human route). Strip internal operation IDs, principal IDs, policy decisions and diagnostics; never forward the raw internal envelope. Human staff render the same safe projection and treat citizen-carried text as citizen assertions requiring independent verification.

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

## 7. Bounded request and execution profile

These are **proposed BC Gov pilot defaults**, not Microsoft/A2A protocol limits. A versioned capability may tighten them; increases require load/privacy review. The lowest remaining caller, gateway and backend limit wins.

| Limit | Pilot default | Enforcement |
|---|---|---|
| A2A/MCP JSON request and tool-result bytes | 64 KiB decoded UTF-8 each | Edge and host before deserialization/context assembly; reject oversize with HTTP 413; bound decompression or reject compressed bodies |
| Citizen message / handoff summary | 8,000 / 2,000 Unicode characters | Every HTTP/A2A host after byte limit; reject over-limit input, do not silently truncate legal facts |
| Collections / nesting | 20 message parts, 50 collection items, JSON depth 10 | Typed adapter; disallow arbitrary files, Base64 and model-selected URLs in pilot delegation |
| Synchronous deadline | 15 seconds end-to-end | Absolute server-minted deadline; cancellation propagates to children; the 8-second p95 SLO remains a separate target |
| Delegation / model / tools | Depth 4; 2 generative model attempts and 2 classifier attempts total including retries; 1 specialist and 4 tool calls per turn | Deterministic intermediate nodes do not spend generative hops; maintain visited IDs; classifier calls also consume the total spend/token budget |
| Tokens | 8,000 aggregate input + output, including retries/classifiers | Reserve estimated tokens before dispatch and cap generated output at 1,000 per call; reconcile actual usage; deny when exhausted |
| Transient retries | At most 1 retry per idempotent operation within the shared budget | 429/temporary 5xx only, jitter + bounded Retry-After; no auth/schema/approval retry; disable hidden SDK retries |

Authenticate internal A2A callers with audience-bound Entra tokens. Only the declared anonymous Tier A edge operations are public; the gateway uses its own restricted identity downstream. Validate issuer, audience, tenant, expiry, exact principal and required scope/role. A signed Agent Card describes an endpoint but does not authenticate a caller. Resolve endpoints only from approved registry releases; block arbitrary URL redirects, link-local/metadata addresses and unapproved egress destinations.

Pin and test A2A v1.0 method/card negotiation; do not advertise v1.0 for the legacy `message/send` adapter. Reject unsupported versions, methods, modalities and unexpected fields. Foundry's current hosted-agent profile supports single-turn `SendMessage` and requires explicit v1.0 selection; BC internal `task_id` is correlation metadata, not permission to send unsupported A2A `taskId`/`contextId` fields. [Microsoft hosted-agent constraints](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents).

Transport/auth/size failures use appropriate HTTP status; valid A2A JSON-RPC failures use the selected protocol's error envelope, and MCP tool failures follow MCP semantics. RFC 9457 Problem Details applies to REST/BFF errors or an explicitly versioned error detail, not as a replacement for protocol envelopes. Every error is sanitized. Orchestration outcomes in §3 remain separate from Justice's four compliance statuses; absent evaluation never maps to `PASS`.

## 8. MCP authorization and approval profile

All remote tools traverse the zone APIM `/mcp` route using Streamable HTTP. Allow only negotiated protocol methods, including necessary initialization notifications, tool calls and configured session lifecycle operations; do not confuse an HTTP method allowlist with a JSON-RPC tool allowlist. Filter `tools/list` and authorize **each** `tools/call` by principal, zone, capability version, tool name, action, resource and citizen/purpose context. Bind any session identifier to the authenticated principal and citizen context; a session ID is not a credential.

APIM validates tokens and applies admission/schema policies where supported; the MCP backend validates arguments and resource ownership again. Gateway support alone does not supply object authorization, approval persistence, revocation caching or global budget accounting: these are application/policy-service responsibilities. Managed-identity backend auth must carry trusted, audience-bound caller context rather than arbitrary forwarded headers. Test that calling the backend directly cannot bypass these checks. [Microsoft MCP security guidance](https://learn.microsoft.com/en-us/azure/api-management/secure-mcp-servers).

Local `load_skill` and `read_skill_resource` can be policy-approved for verified bundles without a user prompt; `run_skill_script` is disabled in Zone 1 and needs scoped approval plus sandbox controls elsewhere. No direct tool registration bypasses this policy. Consequential operations bind approval and idempotency to the normalized action digest, principal and resource; durable state must prevent duplicate effects across retries and replicas. See [application boundaries](application-architecture.md#5-skill-and-tool-approval-boundary).

## 9. Existing YAML publication compatibility

The checked-in `bcgov.ai/v1alpha1` examples use nested camelCase fields, whereas §1 describes the normalized runtime contract. They are **authoring examples, not deployment-ready manifests**. A publisher must validate a versioned schema and explicit mapping before signing; no silent default may infer a trust zone, approval, identity assurance or protocol from a capability name.

| Authoring field | Normalized field / rule |
|---|---|
| `metadata.id`, `metadata.version`, `metadata.owner` | `id`, `version`, `owner`; stable dot-separated IDs; `agent://` is a registry reference, not a network endpoint |
| `kind` + `invocation.protocol` | Explicit mapping to `a2a_v1`, `deterministic_api`, `web_form_redirect`, `authoritative_content` or `human_service`; `AgentCapability` + `https` alone is ambiguous |
| `policy.trustZone`, `policy.approvalStatus` | `trust_zone`, `approval_state`; missing/conflicting values reject publication |
| `discovery.intents`, `discovery.exclusions`, `discovery.deterministicFilters` | `supported_intents`, `exclusions`, `deterministic_filters` |
| `policy.legalInformationOnly`, `policy.requiredDisclaimerRef` | `legal_information_only`, `required_disclaimer_ref`; resolve disclaimer at release |
| `assurance.escalation`, `operations.healthEndpoint` | `escalation_route`, `health_endpoint`; verify actual target/receiver |

The publisher must also require advice-boundary triggers, classification/purpose, input/output schema references, effective dates, approved endpoint audience and environment bindings. A TEST URL cannot become a production route because `environments` includes production. Reject placeholders, missing references and undocumented identity assurance. Reconcile `metadata.status` with `policy.approvalStatus`; neither self-assertion is release authorization. Legacy handoff examples need an explicit versioned adapter to the §2 envelope; no direct pass-through of client-supplied identity/consent.

Schema publication and compatibility tests belong to `WP-01`; a YAML parse check proves syntax only. The [hardening changelog](architecture-hardening-changelog.md) records current validation and remaining contract gaps.

## 10. Publication and policy schema delivery boundary

WP-01 must deliver versioned JSON Schemas and fixtures for authoring manifests, normalized runtime manifests, server-minted handoffs, §3a results, delegated publisher grants, authoritative Agent Cards, ADR-020 attestations and ADR-022 policy decisions. Proposed paths are `contracts/schemas/{capability-authoring,capability-runtime,handoff,result,publisher-delegation,agent-card,attestation,policy-decision}.schema.json` and `contracts/tests/`; these are future deliverables, not checked-in validators today. One versioned adapter implements §9; Justice consumes the same schemas by pinned version/digest, not a permanent fork.

Explicit mapping additions: `policy.minimumIdentityAssurance` → `identity_assurance`; `policy.adviceBoundaryTriggers` → `advice_boundary_triggers`; `invocation.inputSchema`/`outputSchema` → resolved schema digests; endpoint references → separately approved environment URL, audience and protocol bindings. An authenticated citizen capability with assurance `none` is rejected; workforce `idir` is confined to Zone 3. Require `policy.trustZone`, legal-information/disclaimer fields, output schema and effective dates in the template. `agent://` is a registry identifier, never an HTTP URL. The legacy handoff example's identity/consent blocks are server-minted only and must be rejected if supplied by external callers.

No schema-valid or `approved` YAML record is release authority without owner approval evidence and an admitted signature. Placeholder, archived/unresolvable instruction, TEST-to-production and unapproved direct ACA endpoints block publication. Cross-repository manifest fixtures must include today's two Justice records as expected rejections until P2-06. Q14/ADR-019 supplies namespace/zone signing constraints; Q15/ADR-020 supplies attestation consumer gates; ADR-022 assigns policy ownership. Enforce strict enum/length/collection bounds and duplicate-key rejection before normalization.
