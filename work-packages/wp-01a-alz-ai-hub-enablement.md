# WP-01A: AI Services Hub & Azure Landing Zone Enablement (Pre-Spike Gate)

- **TOGAF ADM:** Preliminary & Phase A / D *(Platform & Landing Zone Readiness)*
- **Parent Plan:** [implementation-plan.md](../implementation-plan.md) • [work-packages/README.md](README.md)
- **Empirical Basis:** [BC Gov ALZ & AI Services Hub Experiment (Nov 2026)](../research/alz-ai-hub-experiment-2026-11.md)

## Purpose

Resolve the BC Gov Azure Landing Zone (ALZ) and shared **AI Services Hub** platform blockers discovered during the November 2026 Small Claims Container App experiment so that `WP-02` (Stage 0 3-Day Compatibility Spike) can execute with a clear go/no-go decision between **Foundry Hosted Agents** and **Azure Container Apps (Plan B)**.

## Scope

1. **AI Services Hub Enablement & Governance Alignment**
   - Confirm whether tenant Foundry projects in the shared hub (`bcgov/ai-hub-tracking` / `infra-ai-hub`) are the current `AIServices` kind (post-2026-06-25 for private ACR compatibility) and whether `ai_agent.enabled = true` + project endpoint exposure + `Foundry User` RBAC is on the hub roadmap.
   - If the shared hub will remain a model/gateway host only, submit a formal **Azure Policy exemption request** for `Deny deployment of selected Azure AI Services` to evaluate **self-hosted Foundry Hosted Agents** in a private, VNet-injected Zone 1 Foundry project (`Standard` setup with BYO Storage, AI Search, Cosmos DB, a dedicated `/27`+ `Microsoft.App/environments` subnet, post-2026-06-25 private ACR, and `Foundry User` RBAC) in the Front Door ALZ spoke — and compare operational overhead/session billing against self-hosted Azure Container Apps (Plan B).
   - Clarify **Key Vault secret ownership and rotation** with the Hub team (confirming the working assumption that spoke Key Vault keys are populated when the Hub AI key is issued vs. reading from the hub-provisioned per-tenant Key Vault `<tenant short name>kv<random suffix>` or `/internal/apim-keys`), and enforce explicit expiration dates on all Key Vault secret writes per Azure Policy `Enforce-GR-KeyVault` (*"Secrets should have the specified maximum validity period"*, 90-day pattern).
2. **Protocol & Gateway Compatibility (APIM / Responses API / Private Route)**
   - Confirm official tenant support for the private Hub APIM endpoint (`ai-services-hub-<env>-apim.azure-api.net` over `privatelink`) from Container Apps subnets (or register spoke CIDRs in `external_peered_projects`) to avoid public App Gateway WAF `403` errors.
   - Record the Foundry-side A2A constraints (Learn, 2026-11-22) in the gateway design: v1.0 only, `A2A-Version: 1.0`, single-turn text `SendMessage`, requires the Responses protocol. The tested app's A2A host handles `message/send`, so this dependency on `/responses` makes the PII-policy fix a gate for Foundry-hosted A2A as well as for Responses.
   - Resolve the Hub APIM PII-redaction policy conflict (`pii-anonymization.xml` rewriting `input` to `messages` and returning HTTP `400` on `/openai/v1/responses`) for test/agent tenants.
3. **FOIPPA Residency & Model Deployment Alignment**
   - Verify availability of Canadian-resident (`Standard` / Canada-pinned) model deployments instead of `GlobalStandard` deployments before processing any real citizen text in `WP-03`.
   - Ask the Hub team whether **Microsoft Decision 1.1** (GA, Ignite Nov 2026) can be exposed to tenants in Canada Central/East for low-cost prompt classification and routing.
4. **ACA Plan B Operational Baseline (Verified Fallback)**
   - Codify the proven Container Apps Plan B pattern from `small-claims-agent-app` as the default immediate spike runtime if Foundry Agent Service is not yet enabled:
     - Private ACA environment (`internal_load_balancer_enabled = true`) + app `ingress.external_enabled = true` + `GET /bcgovhealthcheck` (`200`).
     - Swappable agent/model adapter seam (allowing clean migration from Hub `/chat/completions` to Foundry Hosted Agents / Responses / A2A later).
     - Private DNS resolution verification for the ACA default domain from spoke subnets and Hub perimeter (beyond jumpbox SNI/`Host` proxying).
5. **Follow-Up Technical Research** *(Completed Nov 2026)*
   - Completed deep-dive research notes under `research/`:
     1. [Microsoft Agent Framework (MAF)](../research/microsoft-agent-framework-maf.md) — recommends standardizing on MAF 1.0 (Python) with a 3-layer seam (`core/`, `clients/`, `hosts/`) for adapter-only portability between ACA Plan B and Foundry Hosted Agents.
     2. [Foundry Hosted Agents](../research/foundry-hosted-agents-deep-dive.md) — confirms VNet injection cannot be retrofitted, private ACR requires post-2026-06-25 projects, and per-session VM billing favors stateless ACA for Zone 1 Front Door routing vs. Hosted Agents for stateful specialists.
     3. [Microsoft Decision 1.1](../research/microsoft-decision-1-1-routing.md) — confirms dedicated `/providers/microsoft/v1/systemone` API (~123 ms, $0 output tokens, batched `noul`/`choice`/`score`), requiring explicit Hub APIM routing, `pii-anonymization.xml` bypass, and Canada regional `Standard` residency confirmation.

## Exit Criteria

- Written response from the **BC Gov AI Services Hub team** on Agent Service enablement, private APIM support, PII-redaction/Responses API compatibility, and Canada-resident model deployments.
- Decision recorded for `WP-02`: proceed with **Foundry Hosted Agents** (via Hub or approved policy exemption) **or** execute `WP-02` on the validated **ACA Plan B** runtime with a swappable adapter seam.
- ACA default-domain private DNS resolution verified across spoke subnets (not just jumpbox loopback proxy).
- Hub tenant project and hosted-agent availability confirmed for Canada Central/East (Learn lists both as hosted-agent regions; Hub exposure is still unconfirmed).
- MAF and Foundry Hosted Agents research notes added to `research/`.

## Stage 3 acceptance amendment

The [unified register](README.md#unified-exit-gate-and-ownership-register--stage-3-synthesis) supersedes any implication that TEST reachability closes security. Add SVR-07 per-workload credentials in Key Vault, documented single header, workload quota isolation, rotation/expiry drill and confirmed managed-identity support (Unknown until tested). Q9 covers embeddings and Document Intelligence as well as inference. Do not disable PII controls globally or approve a protocol redaction bypass; require a protocol-preserving policy. Unsupported Foundry or Decision routes remain disabled while the secured ACA baseline proceeds with synthetic data. Document the supported private-state bootstrap path with WP-01C.
