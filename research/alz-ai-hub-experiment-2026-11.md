# Applied Research: BC Gov Azure Landing Zone & AI Services Hub Experiment (Nov 2026)

> **Status:** Applied empirical findings from a live BC Gov Azure Landing Zone (ALZ) + AI Services Hub experiment (November 2026).
>
> **Reference Implementation:** Small Claims intake prototype (`small-claims-agent-app`) and reusable ALZ operational plugin (`jag-azure-platform`), tested in a Protected B-aligned TEST landing-zone subscription using synthetic/non-PII data only.

## 1. Experiment Objective & Pivot

The experiment tested whether a domain specialist agent (based on the Small Claims Notice of Claim intake assistant) could be deployed as a **Microsoft Foundry Hosted Agent** inside a BC Gov Azure Landing Zone subscription via Azure Bastion and a jumpbox.

- **Initial goal:** Provision a Foundry project (`AIServices`) and deploy a Foundry Hosted Agent inside the private ALZ network.
- **Outcome:** Creating a team-owned Foundry project was blocked by management-group Azure Policy, and the shared **BC Gov AI Services Hub** does not currently expose Foundry Agent Service or the OpenAI Responses API to tenants.
- **Pivot (Plan B validated):** Packaged the React + FastAPI intake assistant as a self-contained **Azure Container App** behind the private Container Apps Internal Load Balancer (ILB), calling the AI Services Hub `/openai/v1/chat/completions` endpoint over a private APIM path and accessed locally over a Bastion SSH tunnel/proxy.

---

## 2. Empirical Findings (ALZ & AI Services Hub)

### 2.1 Management-Group Policy Blocks Team-Owned Foundry Projects
- Azure Policy **`Deny deployment of selected Azure AI Services`** rejects creating a Foundry account/project (`Microsoft.CognitiveServices/accounts`, kind `AIServices`) in landing-zone project subscriptions even when `public_network_access_enabled = false`.
- Provisioning Azure AI Services in ALZ subscriptions is restricted to the shared **AI Services Hub**. Deploying a dedicated Foundry project requires either hub-managed enablement or a hub-approved policy exemption.

### 2.2 AI Services Hub Is Currently a Model Gateway, Not an Agent Host
- While each hub tenant has a dedicated, hub-managed Foundry project inside the shared hub, **`ai_agent.enabled` defaults to `false`** across the hub configuration (`bcgov/ai-hub-tracking` / `infra-ai-hub`) and no `api/projects` or Agent Service endpoint is routed to tenants.
- Querying `{base}/internal/tenant-info` confirmed the active tenant surface is limited to:
  - **Enabled:** Azure OpenAI chat/embeddings (`gpt-4.1*`, `gpt-5*`, `gpt-5.6-luna/sol/terra`, `text-embedding-3-*`), Document Intelligence (`/documentintelligence/...`), and a Storage proxy (`/storage/{container}/{blob}`).
  - **Disabled / Not exposed:** Foundry Agent Service, AI Search, Speech, and Content Understanding (opt-in only, deployed in Canada Central).
- **FOIPPA / Residency Gap (`GlobalStandard`):** All tenant OpenAI deployments observed in `tenant-info` are **`GlobalStandard`** hosted via the shared hub in **Canada East**, meaning model inference may execute outside Canada. Regional `Standard` or Canada-pinned deployments must be confirmed before any Zone 1/Zone 2 production pilot with real citizen input.

### 2.3 Hub APIM PII Redaction Breaks the OpenAI Responses API
- Live endpoint probes against the hub APIM gateway showed:
  - `/openai/v1/chat/completions` → **HTTP 200** (working).
  - `/openai/v1/responses` → **HTTP 400 (`unsupported_parameter: 'messages'`)** even when only `input` was sent. The per-tenant PII anonymization policy (`pii-anonymization.xml`, backed by Azure AI Language) only understands chat `messages` and rewrites the request body, breaking the Responses API.
  - `/openai/assistants` → **HTTP 404** (not exposed on this route).
  - `/api/projects` → **HTTP 404** (not routed).
- In addition, when per-tenant PII redaction is enabled, entity masking replaces names and addresses with `#` characters, which breaks form-intake workflows (e.g., Notice of Claim party names/addresses) unless the hub team scopes `excluded_categories` or disables redaction for the tenant.

### 2.4 Private APIM Endpoint Works (Bypassing Public App Gateway WAF 403)
- Calls from the ALZ jumpbox to the public hub gateway (`test.aihub.gov.bc.ca`) returned **HTTP 403 Forbidden** from `Microsoft-Azure-Application-Gateway/v2` due to the platform's shared egress IP.
- Calling the hub APIM private endpoint directly (`ai-services-hub-test-apim.azure-api.net` resolving via `privatelink.azure-api.net` to a `10.x` address) returned **HTTP 200** for both `/internal/tenant-info` and chat completions.
- **Open operational check:** Confirm with the AI Services Hub team that direct private APIM access is officially supported for tenant workloads (or register the spoke CIDR in `external_peered_projects`) and verify reachability from Container Apps subnets, not only the jumpbox subnet.

### 2.5 Foundry Hosted Agents Private-Networking Prerequisites
Mapping Microsoft's Foundry Hosted Agents documentation against ALZ guardrails surfaced four strict prerequisites before Foundry Hosted Agents can run in a Protected B landing zone:
1. **Current Foundry project kind only:** Must be `Microsoft.CognitiveServices/accounts` (kind `AIServices`) with a child project — classic hub-based ML workspaces do not support Agent Service.
2. **Delegated subnet in the platform VNet:** Outbound VNet injection requires a dedicated `/27` or larger subnet delegated to `Microsoft.App/environments` inside the platform-provisioned, hub-peered VNet (creating team VNets is forbidden).
3. **Standard setup (BYO data resources):** VNet injection requires bringing your own private Storage, AI Search, and Cosmos DB (Standard setup rather than Basic).
4. **Private ACR cutoff date:** Only Foundry projects created **after 2026-06-25** support pulling Hosted Agent images from a **private Azure Container Registry**. Because ALZ policy denies public PaaS endpoints, older Foundry projects cannot host private container agents.

### 2.6 Azure Container Apps & ALZ Guardrail Realities (Plan B)
Deploying the Container App pivot validated key ALZ networking and operational invariants:
- **Two-level ACA ingress:** In a private Container Apps environment (`internal_load_balancer_enabled = true`), any app reachable from other VNet subnets, ExpressRoute, or the Hub perimeter probe **must** set `ingress.external_enabled = true` (leaving it `false` returns Envoy HTTP `404` to VNet callers).
- **Perimeter health contract:** Services behind the perimeter must return HTTP `200` on `GET /bcgovhealthcheck` (keeping `/bcgovhealthcheck` green while degrading optional AI dependencies gracefully).
- **Multi-app ILB routing & local dev access:** All Container Apps in an environment share one ILB IP and are differentiated strictly by **TLS SNI and `Host` header**. Local developer testing succeeded via Bastion SSH SOCKS tunnel + a local SNI/`Host`-forwarding proxy (`localhost:9000`) and via a jumpbox loopback systemd proxy (`127.0.0.1:8081` forwarded over `az network bastion ssh ... -L`). Private DNS resolution for the ACA default domain from outside the jumpbox remains an item to verify.
- **Core ALZ invariants:** No team VNets; atomic subnet + NSG creation (`azapi_resource`); `public_network_access_enabled = false` on all PaaS data resources; `lifecycle { ignore_changes = [private_dns_zone_group] }` on Private Endpoints (Hub policy attaches DNS); Canadian regions only (`canadacentral` / `canadaeast`); private ACR only; **Key Vault secret expiry enforced by policy** (`Enforce-GR-KeyVault` — *"Secrets should have the specified maximum validity period"*, 90-day pattern; secret writes without an expiration date are denied).

---

## 3. Validated Plan B Architecture Pattern (`small-claims-agent-app`)

The pivoted prototype demonstrated a clean, low-risk **ACA Plan B** pattern that aligns directly with `bcgov-ai-front-door` principles:

1. **Swappable Model/Agent Seam (`IntakeAssistant` Protocol):** Model calls are isolated behind a narrow interface (`AzureHubAssistant` → Hub `/chat/completions`, `max_completion_tokens`, HTTP 429 exponential backoff, zero message-body logging, graceful fallback to deterministic scripted guidance). A Foundry Hosted Agent (Responses or A2A protocol) can replace the adapter later without rewriting UI, routing, or deterministic logic.
2. **Progressive Disclosure Grounding:** Bundled `AGENT.md` and `SKILL.md` artifacts are loaded into a versioned system prompt (`PROMPT_VERSION`) that restricts the LLM to step-level clarification (no legal advice, no filing claims).
3. **Deterministic Action Boundary:** Form validation and PDF generation remain strictly deterministic (`POST /api/render`), never executed directly by the LLM.
4. **Deterministic-First Hybrid Pipeline (V2 MAF Learning):** Combining "old-world" deterministic controls (`StepValidatorExecutor` executing a skill-owned `step-rules.json` for postal codes, phones, legal names, valid choices/aliases, and reviewed FAQs, followed by `TurnGateExecutor` for statutory thresholds/escalations — verified live at `0.144s` over Bastion) ahead of the MAF LLM agent cuts 70–90% of routine turns to **0 LLM calls** while constraining the LLM to valid choices on genuine edge cases. Live testing also surfaced an important SDK detail: Azure OpenAI deployment URLs containing `?api-version=...` must split `api-version` into `default_query` before stripping `/chat/completions` when initializing `OpenAIChatCompletionClient`.

---

## 4. Impact on `bcgov-ai-front-door` Architecture & Delivery

| Workbench Area | Impact from Empirical Findings |
|---|---|
| **Stage 0 Spike (`WP-02`)** | **ACA Plan B is now the proven immediate execution path** inside BC Gov ALZ today; Foundry Hosted Agents (`Q1–Q6`) remain blocked until AI Services Hub enablement or policy exemption is resolved. |
| **Pre-Spike Gate (`WP-01A`)** | Added [WP-01A](../work-packages/wp-01a-alz-ai-hub-enablement.md) to track AI Services Hub engagement (Agent Service enablement, Responses API vs. PII redaction, `GlobalStandard` vs. Canada-regional deployments, private APIM confirmation, and Foundry exemption path). |
| **FOIPPA / Data Residency** | Highlighted that current Hub tenant models are `GlobalStandard` (Canada East hub, potentially global inference). Must be resolved with OCIO/Hub before processing real citizen text. |
| **Protocol & Gateway Design** | Confirmed that Hub APIM PII-rewriting policies can break newer OpenAI/Foundry APIs (`/openai/v1/responses`). Any Front Door APIM policy must preserve protocol compatibility (Responses, A2A v1.0, MCP `/mcp`). |

---

## 5. Questions for the AI Services Hub Team

1. **Private APIM support:** Confirm that reaching `ai-services-hub-<env>-apim.azure-api.net` over its private endpoint is supported for tenant workloads across all spoke subnets (or register spoke CIDRs in `external_peered_projects`), and confirm whether public-host WAF `403` from shared ALZ egress is expected.
2. **PII redaction vs. Responses API:** Can per-tenant PII redaction be disabled or scoped in TEST (or updated to support `input` as well as `messages`) so `/openai/v1/responses` functions?
3. **Foundry Agent Service roadmap & project access:** Is the tenant's hub-managed Foundry project of the current `AIServices` kind (created post-2026-06-25 for private ACR), and is there a roadmap to set `ai_agent.enabled = true`, expose project endpoints, and grant `Foundry User` RBAC — or should Front Door request an exemption to run a dedicated Foundry project in its own ALZ spoke?
4. **Data residency (`GlobalStandard` vs. Regional `Standard`):** Can Canadian-resident (`DataZone` / Regional `Standard`) model deployments be provisioned for Zone 1/Zone 2 citizen workloads to satisfy FOIPPA s.30.1?
5. **AI Search & Storage proxy:** What is the authorization model for the hub Storage proxy, and can dedicated AI Search be enabled per tenant or should the Front Door provision its own private AI Search in the spoke?
6. **Key Vault secret ownership & rotation (`Enforce-GR-KeyVault`):** Working assumption is that the spoke Key Vault secret (`azure-openai-api-key`) is created/populated when the Hub AI key is issued, with a 90-day expiry matching `Enforce-GR-KeyVault`. Confirm with the Hub team whether onboarding writes into the spoke Key Vault, or whether apps should instead read from the hub-provisioned per-tenant Key Vault (`<tenant short name>kv<random suffix>`, distinct from the shared hub vault's `<tenant>-apim-primary-key`) or refresh via `/internal/apim-keys`.
7. **Self-hosted Foundry Hosted Agents (spoke exemption vs. Hub-hosted vs. ACA):** If the shared Hub does not expose Foundry Agent Service, what is the approval path for a **self-hosted Foundry project** in the project's own ALZ spoke (policy exemption for `Deny deployment of selected Azure AI Services`, Standard BYO Storage/Search/Cosmos DB, dedicated `/27`+ `Microsoft.App/environments` subnet, post-2026-06-25 private ACR, and Owner/RBAC role assignment for `Foundry User`) versus running self-hosted agent containers directly on Azure Container Apps?
8. **Microsoft Decision 1.1 model availability:** Announced GA at Microsoft Ignite Nov 2026 (`https://commandline.microsoft.com/microsoft-decision-model-ga/`). Azure queries show it present, but it is not yet usable through the tenant Hub gateway. Can the Hub team deploy/expose Decision 1.1 in Canada Central/East for low-cost classification and routing?

---

## 6. Flagged Follow-Up Research Tracks

Tracked for dedicated deep-dive research under `research/` (to be delegated separately):
1. **Microsoft Agent Framework (MAF):** Architecture, hosting models (ACA vs. Foundry Hosted Agents), A2A/MCP SDK support, and portability across Plan B (ACA) and target Foundry runtimes.
2. **Microsoft Foundry Hosted Agents:** Deep dive on protocol libraries (Responses, Invocations, A2A), session sandbox billing/lifecycle, VNet injection subnet sizing, private ACR integration, and Entra Agent ID alignment.
3. **Microsoft Decision 1.1 (GA, Ignite Nov 2026):** Evaluate capabilities, Canadian region/Hub availability, latency, and cost across official sources:
   - `https://commandline.microsoft.com/microsoft-decision-model-ga/`
   - `https://commandline.microsoft.com/microsoft-decision-1-model-foundry/`
   - `https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/introducing-microsoft-decision-1-1-build-faster-more-efficient-ai-applications-w/4573877`
   - **Opportunity 1 (Hybrid specialist gating):** Examining prompts inside a domain agent (e.g., Small Claims) to cheaply classify and route to **deterministic code/tools**, **full LLM reasoning**, or **human escalation**.
   - **Opportunity 2 (Front Door federated routing):** Fast, low-cost intent classification at the BC.Gov Front Door to route citizens to the right **federated domain/specialist agents**, deterministic lookup/tool paths, or direct **human service escalation** alongside rules and semantic shortlisting.
