# TOGAF Work Packages (`work-packages/`)

Architecture-level work packages aligned to [implementation-plan.md](../implementation-plan.md) and [contracts-v0.md](../architecture/contracts-v0.md).

## WP-01: Pre-Spike Landing Zone & Contracts v0
- **TOGAF ADM:** Preliminary & Phase A
- **Scope:** Freeze `contracts-v0.md` (manifest schema, unified A2A extension envelope, outcome taxonomy, in-process skill revocation contract); finalize `/24` IP subnet budget; file Public Cloud Service Requests for hub firewall egress and second `/24`; kick off parallel SME track for 200+ golden utterances and versioned statutory rule data.
- **Exit Criteria:** Contracts v0 approved for spike; network/egress tickets submitted; `architecture-registry.json` validated.

## WP-01A: AI Services Hub & Azure Landing Zone Enablement (Pre-Spike Gate)
- **TOGAF ADM:** Preliminary & Phase A / D *(Platform & Landing Zone Readiness)*
- **Detail:** [wp-01a-alz-ai-hub-enablement.md](wp-01a-alz-ai-hub-enablement.md) • **Evidence:** [ALZ & AI Hub Experiment (Nov 2026)](../research/alz-ai-hub-experiment-2026-11.md)
- **Scope:** Resolve empirical ALZ/AI Hub blockers before `WP-02`: confirm Hub `ai_agent.enabled` roadmap vs. `Deny deployment of selected Azure AI Services` policy exemption; confirm private Hub APIM routing (`privatelink` / `external_peered_projects`) and PII-redaction fix for `/openai/v1/responses`; verify Canada-resident model deployments (`Standard` vs. `GlobalStandard`) and Microsoft Decision 1.1 (`/providers/microsoft/v1/systemone`) availability; clarify Key Vault secret ownership + `Enforce-GR-KeyVault` expiry; verify ACA default-domain private DNS.
- **Exit Criteria:** Written AI Hub response + runtime decision recorded for `WP-02` (Foundry Hosted Agents vs. validated ACA Plan B with swappable adapter seam).

## WP-01B: Small Claims V2 MAF Reference Specialist & ACA-to-Foundry Portability
- **TOGAF ADM:** Phase C / D *(Reference Specialist Implementation & Runtime Portability)*
- **Detail:** [wp-01b-small-claims-v2-maf-specialist.md](wp-01b-small-claims-v2-maf-specialist.md) • **Research:** [MAF 1.0](../research/microsoft-agent-framework-maf.md) • [Foundry Hosted Agents](../research/foundry-hosted-agents-deep-dive.md) • [Decision 1.1](../research/microsoft-decision-1-1-routing.md)
- **Scope:** Refactor the V1 Small Claims Container App (`small-claims-agent-app`) into a V2 **MAF 1.0 (Python)** reference specialist using a 3-layer seam (`core/`, `clients/`, `hosts/`): native `FileAgentSkillsProvider` over existing `SKILL.md` files, deterministic `WorkflowBuilder` + swappable `TurnGate` (rule-based today, Decision 1.1 drop-in later), `AzureOpenAIChatClient` over private Hub APIM, backward-compatible ACA FastAPI host + A2A v1.0 endpoint, and a drop-in Foundry Hosted Agent entrypoint (`PORT=8088`).
- **Exit Criteria:** V2 MAF container runs in-place on TEST ALZ ACA with `/bcgovhealthcheck` `200`, zero UI/API regressions, `enable_sensitive_data=False` OTel, and locally verified A2A + Foundry host entrypoints ready for `WP-02`.

## WP-02: Stage 0 Private-Network Compatibility Spike (3 Days)
- **TOGAF ADM:** Phase B / C / D Validation
- **Scope:** Deploy the minimal Zone 1 stack in Canada Central using **synthetic/non-PII data only** (1 Front Door Hosted Agent or validated **ACA Plan B** container with swappable adapter seam per [Nov 2026 ALZ experiment](../research/alz-ai-hub-experiment-2026-11.md), Small Claims plus the minimum number of evidence-selected comparison Prompt/Container Agents, pre-loaded verified `SKILL.md`, Git → signed Blob → 1 Zone 1 AI Search service, 1 spoke APIM, mocked Azure Functions MCP servers, and form/deterministic workflow fixtures). Exercise `Q1–Q6` end-to-end and prove discovery across content, agent, form, deterministic API/workflow, MCP tool, and human-service capability types.
- **Exit Criteria:** **STRA-before-TEST** gate passed for cross-cloud spike; go/no-go decision recorded for `Q1–Q6`; Plan B (ACA) confirmed if Foundry Agent Service remains blocked; 50–80 utterance smoke test passes.

## WP-03: Stage 1 Zone 1 Public Pilot & Independent Static Fallback
- **TOGAF ADM:** Phase E / F (Transition Plateau 1)
- **Scope:** Authoritative BC.Gov RAG ingestion with freshness metadata (`effective_from`, `expires_at`, tombstones), Prompt Shields on all LLM/RAG/MCP boundaries (S0 quota uplift `>= 500 RPS`), and `*.gov.bc.ca` Markdown sanitization; Key Vault asymmetric signing + in-process verification + `<= 60s` APIM revocation; independent version-immutable static fallback with a signed mutable release/retraction pointer in Canada Central/East behind AFD (10s probes + in-app circuit breaker); Zone 1 deep-link + citizen-carried summary escalation (no Service Bus PII); W3C OpenTelemetry tracing; negative APIM auth tests.
- **Exit Criteria:** >95% precision + coverage on 200+ evals; 0 unauthorized tool calls; p95 `<= 8s`; **Foundry Zero-Data-Retention opt-out, FOIPPA s.27(2) collection notice, AFD edge-PoP residency, and Zone 1 STRA/PIA** signed off.

## WP-04: Stage 2 Deterministic MCP Tasks & External Agent Ingress
- **TOGAF ADM:** Phase F / G (Transition Plateau 2)
- **Scope:** Add 1 deterministic MCP workflow per domain; expose edge-APIM-governed two-tier external AI agent ingress (Tier A cached JSON/read-only MCP + signed static `agent-card.json`; Tier B `mTLS`/`RFC 9421` + A2A v1.0) for Grok, Muse, Duet, Autopilot; enforce separate admission/PTU pools and per-ministry FinOps cost attribution.
- **Exit Criteria:** External agents retrieve deterministic cited guidance with required legal disclaimers without WAF/CAPTCHA breakage; FinOps attribution verified; **Stage 2 PIA/STRA** approved.

## WP-05: Zone 2 Cross-Tenant Identity Spike & Authenticated Pilot
- **TOGAF ADM:** Phase G / H (Transition Plateau 3)
- **Scope:** Run 2-day identity spike resolving Entra External ID (BCSC OIDC) ↔ Entra Agent ID cross-tenant delegation (or BC-owned RFC 8693 sender-constrained transaction-token Plan B); implement `RFC 9396`/BCSC CIBA out-of-band confirmation bound to action hashes; deploy dedicated Zone 2 Web BFF, Search (deterministic `citizen_id eq '<verified_sub>'` proxy), Cosmos DB task/idempotency store, and Service Bus warm handoffs.
- **Exit Criteria:** Token-flow proof signed off by OCIO Security/Privacy; **Legal Services Branch (LSB)** e-filing/consent sign-off + **Algorithmic Impact Assessment (AIA)** + Zone 2 PIA/STRA approved.

## WP-06: Provincial Scale, Ministry Onboarding & Agent 365
- **TOGAF ADM:** Phase H (Ongoing Evolution)
- **Scope:** Self-service GitOps ministry onboarding with automated cross-domain routing regression gates; scale AI Search to S2/dedicated domain services by index count; commit PTUs based on measured demand; enable Agent 365 sync once FOIPPA residency and public-agent licensing are resolved.
- **Exit Criteria:** New domains onboard without Front Door rewrites or routing precision regression.

## WP-01C: Reusable security baseline and POC containment

- **TOGAF ADM:** E/F transition planning and G implementation assurance.
- **Detail:** [wp-01c-security-baseline.md](wp-01c-security-baseline.md).
- **Scope:** Plugin first, binder second, remaining POCs third; preserve P1/P2/P3 IDs in the Justice plan.
- **Exit criteria:** Safe generated fixtures and live workflow parity, private locked state, pinned delivery, verified TLS, auth/encoding/bounds controls and no open Critical/High in the candidate scope. Synthetic-only until later admission.

## WP-03A: Cross-cutting assurance and operational acceptance

- **TOGAF ADM:** G assurance across every plateau; H regression management.
- **Detail:** [wp-03a-assurance-and-operations.md](wp-03a-assurance-and-operations.md).
- **Scope:** Wave 3 evidence starts with Wave 1 tests; forensic reviews, detection, recovery, secret rotation, retention and release packs.
- **Exit criteria:** Required negative tests and CI checks pass, forensic blockers resolved, named owners accept measured recovery/privacy evidence. Runs before each WP-03/04/05/06 admission.

## Hardening acceptance amendment — 2026-11-24

ADR-016–018 and [Q7–Q13](../04-open-questions.md#2026-11-24-hardening-decisions-and-release-evidence) add release gates to the work packages above. No prior TEST connectivity or health result waives them.

- **WP-01:** publish schema/mapping validation; reject incomplete or self-approved manifests and placeholder endpoints.
- **WP-01A:** document supported private Hub route, Canadian model processing and protocol-aware redaction; do not disable PII controls globally. Foundry stays optional.
- **WP-01B:** demonstrate deterministic gates on every enabled host, strict output failure mapping and read/script approval separation; close the linked Justice review findings. Optional adapters are not production-ready on import/smoke tests alone.
- **WP-02:** prove private WAF/APIM/ACA topology, actual workload identity, backend bypass denial, verified TLS, bounded retries and private SHA/digest-pinned delivery with synthetic data.
- **WP-03:** require named service/privacy/security/records owners, verified retention and human routes, negative privacy/auth tests, and measured capacity/fallback. Do not claim zero retention from an abuse-monitoring setting alone.
- **WP-05:** prove citizen delegation, object/purpose authorization, exact-action confirmation, approval expiry and durable idempotency before any transaction.
- **WP-06:** approve Agent 365 export fields/geography/license and asynchronous suspension propagation before enabling integration.

## Unified exit-gate and ownership register — Stage 3 synthesis

This register strengthens every package above; earlier health/import or calendar-time criteria do not waive it. All owners below are roles awaiting named assignment. Evidence is versioned under future `work-packages/evidence/<wp-id>/<release-id>/`; do not store bearer tokens, citizen content or secrets. A package closes only after its owner and security reviewer accept evidence.

| Package / accountable role | Dependencies | Additional mandatory exit evidence | Justice items |
|---|---|---|---|
| WP-01 / provincial contract owner | Stage 2 decisions; ADR-019–022 review | Executable contracts-v0 schemas + strict mapping and invalid fixtures; authoritative cards, result envelopes, delegated signing, attestation and PDP profiles; template/handoff examples aligned; diagram drift check; both Justice manifests rejected until reconciled | P2-06; P3-04; P2-04/07 design |
| WP-01A / Hub + platform owners | Q9, supported network and identity route | Per-workload credential/header and quotas, expiry/rotation; Canadian inference/embeddings/Document Intelligence evidence, protocol-safe redaction; private route and runtime decision. Unresolved geography permits synthetic spike only | P1-08; P2-03/08/12/13 |
| WP-01B / Justice engineering lead | WP-01C Small Claims; WP-01 schemas | Every enabled host runs deterministic gates, exact caller auth, strict bounded input/output, read/script approvals and telemetry canaries; A2A v1.0 interop, not legacy message/send; optional host still gated | P1-03/14/15/16/20/21/22; P2-04/13 |
| WP-01C / platform engineering + Justice lead | Stage 2 findings | Plugin generated fixtures before app regeneration; private state lock and no public toggle; full SHA/image digest pins; TLS/SSH negative tests; hardened app gates per detail | Wave 1a → 1b → 1c; P2-01/P3-03 pulled forward |
| WP-02 / platform network + identity owners | WP-01, WP-01A synthetic route, WP-01B/01C | Q5/Q8 shared evidence: separate Zone 1/2/3 Entra Agent Identity Blueprints, exact oid and permission inheritance; deployment/pull/runtime separation; internal CAE + environment public access disabled, app external ingress only on approved private route; APIM and backend auth, forged-header/cross-zone/direct-bypass rejection, TLS, schema/budget tests; ADR-019/021/022 proof; no production claim from health 200 | P2-02/03/04/05; Q7/Q8/Q10/Q12/Q14/Q16 |
| WP-03 / provincial product + ministry service owners | WP-02; WP-03A; Q9/Q11/Q12 | Measured quality/latency/capacity; 60s revocation and retraction, 30s fallback; independent signed pointer; data/records/human-route acceptance; approved manifest bindings and output encoding | P2-10/12/15; P3-07 |
| WP-03A / security assurance + operations | Continuous from WP-01C; final relevant Wave 2 items | Required CI + negative auth/privacy/output tests; forensic approval; recovery and detection drills; no unresolved blocking findings or unsupported evidence claims | P3-01–07; P2-12/14/15/16 |
| WP-04 / gateway + domain tool owners | WP-03, ADR-022 policy, WP-03A | Per-tools/call object/purpose checks and durable approvals; result-envelope safety; Q7 nonce/replay/client revocation; signed Tier A cache poisoning/retraction tests; FinOps body-free attribution | P2-05/13; P3-01/07 |
| WP-05 / identity + CSO/service owners | ADR-015/020/022; Q8/Q9/Q11/Q15; WP-03A | Real cross-tenant token proof or separately approved STS; exact-action confirmation/replay denial across replicas; subject-bound storage, lifetime/retention/restore, CSO v2 interop; approved privacy/security/legal assessment | P2-07/08/15/16 |
| WP-06 / provincial platform + governance owners | Prior per-capability gates; Q13 | Signed scoped ministry onboarding; schema/zone/protocol regression; capacity and export fields/geography/license approval; asynchronous suspension ≤60s through runtime control state, never a synchronous Agent 365 lookup | P2-06/11; P3-07; new domains repeat WP-01C/03A |

Zone 3 Form Builder is an explicit parallel admission lane: WP-02 isolation + Q16 + P2-09 + WP-03A, with workforce and records approvals; it does not inherit Zone 2 citizen approval or wait for citizen OBO when no citizen transactions exist. Exact paths and commands are in the [Justice execution matrix](../../JAG-CSO-Assistant/docs/planning/architecture-hardening-execution-matrix.md).
