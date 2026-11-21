# TOGAF Work Packages (`work-packages/`)

Architecture-level work packages aligned to [implementation-plan.md](../implementation-plan.md) and [contracts-v0.md](../architecture/contracts-v0.md).

## WP-01: Pre-Spike Landing Zone & Contracts v0
- **TOGAF ADM:** Preliminary & Phase A
- **Scope:** Freeze `contracts-v0.md` (manifest schema, unified A2A extension envelope, outcome taxonomy, `get_skill` revocation contract); finalize `/24` IP subnet budget; file Public Cloud Service Requests for hub firewall egress and second `/24`; kick off parallel SME track for 200+ golden utterances and versioned statutory rule data.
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
- **Scope:** Deploy minimal Zone 1 stack in Canada Central using **synthetic/non-PII data only** (1 Front Door Hosted Agent or validated **ACA Plan B** container with swappable adapter seam per [Nov 2026 ALZ experiment](../research/alz-ai-hub-experiment-2026-11.md), 3 leaf Prompt/Container Agents for Courts/Housing/Benefits with pre-loaded verified `SKILL.md`, Git → signed Blob → 1 Zone 1 AI Search service, 1 spoke APIM, mocked Azure Functions MCP servers). Exercise `Q1–Q6` end-to-end.
- **Exit Criteria:** **STRA-before-TEST** gate passed for cross-cloud spike; go/no-go decision recorded for `Q1–Q6`; Plan B (ACA) confirmed if Foundry Agent Service remains blocked; 50–80 utterance smoke test passes.

## WP-03: Stage 1 Zone 1 Public Pilot & Independent Static Fallback
- **TOGAF ADM:** Phase E / F (Transition Plateau 1)
- **Scope:** Authoritative BC.Gov RAG ingestion with freshness metadata (`effective_from`, `expires_at`, tombstones), Prompt Shields on all LLM/RAG/MCP boundaries (S0 quota uplift `>= 500 RPS`), and `*.gov.bc.ca` Markdown sanitization; Key Vault asymmetric signing + in-process verification + `<= 60s` APIM revocation; independent **WORM-locked** static fallback site in Canada Central/East behind AFD (10s probes + in-app circuit breaker); Zone 1 deep-link + citizen-carried summary escalation (no Service Bus PII); W3C OpenTelemetry tracing; negative APIM auth tests.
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
