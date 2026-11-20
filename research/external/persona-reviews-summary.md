# Multi-Persona Architecture Review Synthesis (4 Pro Subagents)

**Personas:** Security Auditor • Red Team Reviewer • Compliance Reviewer • Performance Analyst  
**Scope:** `00-start-here.md`–`06-architecture-principles.md`, `architecture/*`, `adrs/*`, `implementation-plan.md`, `work-packages/README.md`, `diagrams/*`, `contracts/*`, and `AGENTS.md`.

---

## Executive Summary

All four reviewers confirm the core architectural foundation (centralized out-of-band Agent 365 governance, hybrid deterministic + semantic routing, `A2A v1.0` vs. `MCP /mcp` separation, asymmetric Key Vault signing + independent static fallback, and BC Gov Landing Zone `/24` awareness) is strong—and **independently converged on five high-leverage blockers** to fix before Stage 0/1:

1. **Prompt Shields & Untrusted-Content Sanitization Must Cover ALL LLM Ingress & Retrieval Paths** *(Security + Red Team + Performance)*
   - Currently wired only on APIM `/mcp`, leaving Web App → Front Door, External A2A → Front Door, and Foundry → AI Search RAG unshielded.
   - **Fix:** Enforce Prompt Shields (`userPrompt` + `documents`) at the LLM inference/context-assembly boundary; restrict Markdown links to `https://*.gov.bc.ca` / approved domains and strip `![]()` image beacons; request **S0 quota uplift** (default 100 RPS saturates at ~33–50 turns/s) and evaluate once per turn on aggregated inputs.

2. **Eliminate the `get_skill` Serial LLM Hop & Key Vault Hot-Path Throttling** *(Performance + Red Team)*
   - Calling `get_skill` inside a declarative Prompt Agent adds an extra LLM round-trip (`LLM 2a -> 2b -> 2c`), blowing the `<= 800 ms` routing / `<= 3s` TTFT / `<= 8s` full-answer SLOs, while remote Key Vault `verify` calls cap at 25–200 RPS and `get_skill`-only revocation misses active sessions/static Prompt Agents.
   - **Fix:** Pre-load and verify `SKILL.md` **in-process** in the Front Door / domain wrapper using a cached Key Vault public key + short-TTL (`<= 30s`) monotonic anti-rollback CRL (`crl_seq` + `expires_at`), AND enforce revocation checks on **every APIM `/mcp` and `/a2a` call** (terminating active sessions on revoked versions).

3. **Close Trust-Zone Topology Contradictions & Cross-Tenant Zone 2 Identity Gaps** *(Security + Red Team + Compliance)*
   - `diagrams/technology-landing-zone.mmd` still places APIM in `HubVNet` and puts Zones 1–3 in one `SpokeVNet` with `Foundry_Z1 --> Foundry_Z2`; `architecture-registry.json` shares single PEs (`TECH-006`, `TECH-008`, `TECH-009`) across zones; Zone 2 AI Search ACLs cannot use workforce `AgentIdentity` to isolate citizen `sub` records.
   - **Fix:** Separate Zone 3 into its own subscription/VNet; deploy per-zone Key Vaults, Storage, AI Search services, and spoke APIMs; sever `ACA_Z1 -> Foundry_Z1 -> Foundry_Z2`; wrap Zone 2 AI Search behind a deterministic proxy injecting `citizen_id eq '<verified_sub>'`; bind Zone 2 RFC 8693 transaction tokens (`DPoP`/mTLS `cnf`, `act`, `consent_hash`) and `RFC 9396`/BCSC CIBA confirmation to exact server-side action hashes.

4. **Route External A2A Through APIM, Strip Untrusted Envelope Headers & Isolate Surge Compute** *(Red Team + Performance + Compliance)*
   - External A2A ingress (`diagrams/information-systems-architecture.mmd`) currently bypasses APIM, exposes `front-door-envelope/v0` to caller spoofing, and shares Zone 1 Hosted Agent sandboxes/PTUs with human citizens.
   - **Fix:** Front **all** `/a2a` and read-only `/mcp` ingress with edge APIM (stripping inbound `front-door-envelope/v0`); separate Tier A (cached deterministic JSON / static responses) and Tier B (mTLS + RFC 9421) onto distinct routes; run Zone 1 Front Door on **ACA Dedicated Workload Profile (`minReplicas >= 2`)** and keep MCP Functions warm (`minInstances >= 1–2`); tune AFD health probes (`10s`, `3/2` → ~20s) + in-app circuit breaker + WORM-locked static fallback Storage in Canada Central/East.

5. **Reconcile Cross-Doc Drift, Registry Completeness & BC Gov FOIPPA/STRA/PIA Gates** *(Compliance — Score 71/100)*
   - **Fix:** Align `02-architecture.md` and all `.mmd` diagrams to the **2-LLM-hop cap** (domain front doors = rule/registry nodes), **asymmetric Key Vault signing**, and **Zone 1 deep-link / no-Service-Bus** rule; add the 6 uncataloged core services (**Service Bus**, **Zone 2/3 AI Search**, **Private ACR**, **Azure Monitor**, **Defender/Purview**, **Zone 3 Copilot Studio**) and `TECH-014` registry role to `architecture-registry.json`; expand `Q4` (Groundedness + Task Adherence) and `Q6` (Private ACR + Foundry standard-setup PEs); add **FOIPPA s.30.1 AFD edge-PoP & Foundry Zero-Data-Retention gates**, **STRA-before-TEST** (`WP-02`), and **Stage 2 PIA/STRA** (`WP-04`).
