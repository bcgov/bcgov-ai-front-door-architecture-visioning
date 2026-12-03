# Deep-Dive Technical Research: Microsoft Foundry Hosted Agents for BC Gov AI Front Door

> **Status:** Technical deep-dive research note (November 2026)
> **Scope:** Evaluates **Microsoft Foundry Hosted Agents** (within Microsoft Foundry Agent Service) against the BC Government AI Front Door target architecture ([00-start-here.md](../00-start-here.md)) and empirical BC Gov Azure Landing Zone (ALZ) / AI Services Hub constraints ([alz-ai-hub-experiment-2026-11.md](alz-ai-hub-experiment-2026-11.md)).
> **Work-Package Alignment:** Feeds go/no-go platform decisions for [WP-01A](../work-packages/wp-01a-alz-ai-hub-enablement.md) and [WP-02](../work-packages/README.md#wp-02-stage-0-private-network-compatibility-spike-3-days).
> **Key Architectural Framing:** **ACA + MAF** and **Foundry Hosted Agents + MAF** are **two Azure deployment profiles for running the exact same portable MAF 1.0 application**, not competing agent frameworks (see [Hosting Profiles: ACA vs. Foundry Hosted Agents](../architecture/technologies/hosting-profiles-aca-vs-foundry.md)). Python can host a native MAF `Workflow` directly on Foundry Hosted Agents via `agent-framework-foundry-hosting` (`ResponsesHostServer` / `InvocationsHostServer`) or `azure-ai-agentserver-agentframework`; note that while Foundry Hosted Agents itself is GA, the **Python MAF Foundry hosting integration remains prerelease**, reinforcing ACA + MAF as the controlled production path today while retaining the thin `hosts/foundry_server.py` adapter.

---

## Executive Summary

**Microsoft Foundry Hosted Agents** provide a managed, session-isolated container runtime inside Microsoft Foundry Agent Service for custom-code AI agents (Microsoft Agent Framework, LangGraph, Semantic Kernel, or custom FastAPI/ASP.NET containers). Compared with Prompt Agents, Hosted Agents give full control over deterministic orchestration, progressive disclosure, and non-OpenAI protocols; compared with self-hosted Azure Container Apps (ACA Plan B), they offload session sandboxing, `$HOME`/`/files` persistence, Entra Agent Identity lifecycle, and Foundry gateway protocol translation (`Responses`, `Invocations`, `Activity`, `A2A`).

However, running Foundry Hosted Agents inside a **Protected B BC Gov Azure Landing Zone (ALZ)** imposes strict infrastructure and governance prerequisites verified in November 2026:

1. **Account-creation-time VNet injection & `AIServices` kind:** Must use a current Foundry account (`Microsoft.CognitiveServices/accounts`, kind `AIServices`) with a child project, configured with **Standard setup** (BYO private Storage, AI Search, Cosmos DB) and a dedicated subnet delegated to `Microsoft.App/environments` (`/27` minimum for dev/test; `/24`+ recommended for production) **at initial account creation**—VNet injection cannot be retrofitted onto an existing account.
2. **Private ACR cutoff (`2026-06-25`):** Only Foundry projects created **after June 25, 2026** can pull Hosted Agent container images from a private Azure Container Registry (`publicNetworkAccess: Disabled`) using the project's managed identity (`AcrPull`) and `azureADAuthenticationAsArmPolicy: enabled`. Older projects cannot comply with BC Gov ALZ private-PaaS guardrails.
3. **Outbound model compatibility vs. Hub gateway limitation:** Inside a Hosted Agent container, custom code can call **any** private outbound endpoint—including the BC Gov AI Services Hub's `/openai/v1/chat/completions` endpoint—without requiring the Hub to support `/openai/v1/responses`. The Foundry **incoming** `Responses` protocol adapter (`azure-ai-agentserver-responses`) is decoupled from the **outbound** model API used inside the container.
4. **Session-scoped billing vs. ACA concurrency:** Hosted Agents bill per active session's **allocated** vCPU and memory per hour—including **idle time prior to suspension** (configurable 2–240 minutes, default 15 minutes)—before scaling to zero. For high-concurrency, short-turn Zone 1 public front-door traffic, per-session VM-isolated sandboxes can cost materially more than multi-tenant stateless ACA replicas unless idle timeouts are tuned aggressively or front-door routing remains stateless on ACA while stateful specialist/workspace agents use Hosted Agents.
5. **Immediate ALZ recommendation:** Because `Deny deployment of selected Azure AI Services` currently blocks spoke Foundry accounts and the shared BC Gov AI Services Hub defaults to `ai_agent.enabled = false`, **ACA Plan B with a swappable adapter seam remains the recommended immediate path for `WP-02`**, while `WP-01A` pursues either Hub-managed post-2026-06-25 Foundry project enablement or a spoke Policy Exemption for production evaluation.

---

## 1. Architecture & Runtime Model (November 2026)

### 1.1 How Foundry Hosted Agents Work
Foundry Hosted Agents run customer-authored containerized agent code on Microsoft-managed infrastructure within the **Microsoft Foundry Agent Service**:

- **Packaging & Registry:** Developers package agent code and dependencies into a container image pushed to Azure Container Registry (ACR), or submit a `.zip` source bundle for Foundry to build into an image.
- **Container Contract:** Containers listen on an internal HTTP port—defaulting to **`8088`** (`0.0.0.0:${PORT:-8088}`) via Microsoft's hosting adapter packages (`azure-ai-agentserver-core`, `azure-ai-agentserver-responses`, `azure-ai-agentserver-invocations`) or any framework/HTTP server implementing the protocol endpoints (`/responses`, `/invocations`, etc.). The Foundry data-plane gateway terminates external/private ingress and routes requests into the container; the container never exposes a public port directly.
- **Supported Languages & Frameworks:** Framework- and language-agnostic container runtime. First-party hosting adapters and templates target **Python** and **.NET (C#)** (with **Microsoft Agent Framework**, **LangGraph**, **Semantic Kernel**, **CrewAI**, or custom FastAPI/ASP.NET servers); Node.js/TypeScript or other runtimes work directly via the HTTP container contract.

### 1.2 VM-Isolated Per-Session Sandboxes & State Persistence
- **Session vs. Conversation:**
  - **Session (`agent_session_id`):** The logical isolated execution unit backed by a dedicated **microVM / VM-isolated sandbox** and persistent volume, managed via the `/sessions` API (and preview `computes/default` control APIs for explicit start/stop, network inspection, and log streaming).
  - **Conversation (`conversation_id`):** Message history, tool-call state, and multi-turn threading (managed by the Responses protocol or container code).
- **Persistent Storage (`$HOME` and `/files`):** For volume-backed sessions, Foundry persists the session filesystem (`$HOME` and files uploaded/downloaded through `/files`) across turns and across compute suspension/resume cycles.
- **Session Lifecycle & Idle Suspension:**
  - Sessions can persist for **up to 30 days**.
  - Idle compute timeout is configurable per agent version from **2 to 240 minutes** (default **15 minutes**). After the idle window expires, Foundry deprovisions/suspends the sandbox compute while retaining `$HOME` and `/files`, then rehydrates the sandbox on the next request for that `agent_session_id`.
  - Long-lived tasks preserve in-progress work across process interruptions and support stream reconnection.

### 1.3 Immutable Versioning & Traffic Management
- **Immutable Versions:** Every agent deployment creates an **immutable version snapshot** capturing the container image digest/tag, CPU/memory allocation, environment variables, and enabled protocol list. In-place mutation is not allowed; updates require creating a new version.
- **Traffic Routing Limitation:** A Foundry Hosted Agent endpoint routes **100% of traffic to a single active version**. Native weighted traffic splitting (e.g., 90/10 canary rollouts) is **not supported** on the Hosted Agent endpoint itself. For BC Gov canary/blue-green rollouts (e.g., `WP-03`+ routing prompt/skill updates), traffic splitting must be handled upstream in **Azure API Management (APIM)** or **Azure Front Door** across two named agent endpoints or versions.

### 1.4 Comparison: Prompt Agents vs. Hosted Agents vs. Self-Hosted ACA (Plan B)

| Capability | Foundry Prompt Agents | Foundry Hosted Agents | Self-Hosted Azure Container Apps (Plan B) |
|---|---|---|---|
| **Code & Orchestration** | Portal/API prompt + built-in tools only | Full custom code (MAF, LangGraph, FastAPI, .NET) | Full custom code (MAF, FastAPI, .NET, React BFF) |
| **Isolation Boundary** | Multi-tenant managed inference | VM-isolated sandbox per `agent_session_id` | Shared/dedicated ACA replicas (app-managed tenant/session isolation) |
| **State & Filesystem** | Managed threads + file search | Built-in `$HOME` & `/files` volume persistence (up to 30 days) | Stateless by default (BYO Redis/Cosmos/Blob for session state) |
| **Protocols** | Responses, Activity, A2A | Responses, Invocations (HTTP + WebSocket), Activity (bridged), A2A v1.0 | Custom-built (FastAPI/MAF must expose REST, A2A, SSE/WS directly) |
| **Traffic Splitting** | N/A (version pin) | Single active version (100% cutover only) | Native ACA revision traffic splitting (blue/green, canary) |
| **Agent Identity** | Foundry-managed Entra Agent ID | Auto-provisioned Entra Agent ID per agent | Managed Identity (UAMI/SAMI) or custom Entra app registration |
| **ALZ Readiness (Nov 2026)** | Blocked by ALZ policy / Hub `ai_agent.enabled=false` | Blocked by ALZ policy / Hub `ai_agent.enabled=false` | **Validated today** in Protected B ALZ (`small-claims-agent-app`) |

---

## 2. Protocol Libraries, Endpoints & Gateway Compatibility

### 2.1 Supported Inbound & Outbound Protocols
Hosted Agent versions declare one or more protocols on the Foundry data plane (`https://{account}.services.ai.azure.com/api/projects/{project}/agents/{agent_name}/endpoint/protocols/...`):

| Protocol | Wire Format & Endpoint Shape | Primary Use Case | BC Gov AI Front Door Fit |
|---|---|---|---|
| **Responses** | OpenAI-compatible HTTP/SSE (`/responses` in container; Responses API on Foundry gateway) | Conversational user-facing chat, `conversation_id` threading, streaming | Ideal for Zone 1/2 conversational specialist agents and BFF streaming |
| **Invocations (HTTP)** | Arbitrary JSON/binary ("blob-in, blob-out") with custom SSE streaming (`/invocations`) | Webhooks, AG-UI custom frontends, Durable Functions triggers, deterministic JSON APIs | Strong fit for Front Door structured routing payloads and deterministic sub-workflows |
| **Invocations (WebSocket)** | Full-duplex WebSocket upgrade (`GET /agents/{agent_name}/endpoint/protocols/invocations_ws?api-version=v1&agent_session_id={id}`), text/binary frames up to ~1 MB, returns `x-agent-session-id` header | Real-time bidirectional voice, live transcription, interactive streaming | Future accessibility/voice channels; not required for `WP-02` |
| **Activity** | Microsoft 365 / Bot Framework Activity schema (auto-bridged by Foundry from `Responses` protocol) | Publishing agents directly to Microsoft Teams / M365 Copilot | Relevant only for **Zone 3 internal employee** channels (aligns with `00-start-here.md` constraint) |
| **A2A (v1.0 GA)** | JSON-RPC over HTTP + Agent Card discovery (inbound A2A task API; outbound A2A tool) | Standardized agent-to-agent delegation with Entra ID auth | **Core Front Door invariant:** Front Door ↔ Domain Agents and External Tier B A2A ingress |

### 2.2 Calling External MCP Servers: Azure APIM `/mcp` vs. Foundry Toolbox MCP
The BC Gov AI Front Door architecture requires **Azure API Management (AI Gateway)** over Streamable HTTP (`/mcp`) as the mandatory tool governance boundary (JWT/Entra Agent ID validation, rate/quota limits, schema enforcement, audit logging). Hosted Agents can invoke MCP tools in two complementary ways:

1. **Direct/Managed MCP over APIM `/mcp` (Recommended Primary Boundary):**
   - Azure APIM exposes backend REST APIs and Azure Functions as remote **Streamable HTTP MCP servers** (`/mcp`), enforcing Products, quotas, Entra token validation, and PII/Prompt Shield policies at the gateway.
   - Inside a Hosted Agent container (e.g., via MAF or `MCPToolResource`), the agent calls the private APIM `/mcp` endpoint over the injected VNet, authenticating with its Entra Agent Identity token.
2. **Foundry Toolbox (Managed MCP Endpoints):**
   - Foundry Toolbox bundles remote MCP server connections at the Foundry project level for centralized credential management, approval policies (`always` / `never`), versioning, and reuse across Prompt and Hosted Agents.
   - **Architectural alignment:** Even if Foundry Toolbox is used inside a Foundry project for convenience or out-of-band tool governance, **Toolbox connections must still point to the spoke Azure APIM `/mcp` endpoint** rather than bypassing APIM to call ministry backends directly. This preserves the non-negotiable separation between tool gateway enforcement (APIM) and agent runtime (Foundry).

### 2.3 Can Hosted Agents Call a `/chat/completions`-Only Gateway?
**Yes—with an important distinction between inbound and outbound protocols:**
- In the November 2026 ALZ experiment ([alz-ai-hub-experiment-2026-11.md](alz-ai-hub-experiment-2026-11.md)), the shared BC Gov AI Services Hub APIM PII-redaction policy (`pii-anonymization.xml`) broke `/openai/v1/responses` (returning HTTP `400 unsupported_parameter: 'messages'`), while `/openai/v1/chat/completions` returned HTTP `200`.
- **Hosted Agent containers control their own outbound HTTP/SDK calls.** A Hosted Agent exposing the Foundry **Responses** or **A2A** protocol *inbound* can still use an OpenAI/Azure OpenAI client targeting `/openai/v1/chat/completions` *outbound* (e.g., against the private Hub APIM endpoint `ai-services-hub-<env>-apim.azure-api.net`) via a thin adapter.
- **Caveat:** Using `/chat/completions` outbound foregoes Azure OpenAI's server-side Responses API features (such as OpenAI-hosted Code Interpreter or server-side conversation state) on the model call itself, and **Prompt Agents** (which are Foundry-managed rather than custom-code) *do* depend on Foundry's native model/Responses integration. Thus, fixing `pii-anonymization.xml` in `WP-01A` remains essential if Prompt Agents or native Responses API features are used through the Hub.

---

## 3. Private Networking & BC Gov ALZ (Protected B) Fit

Mapping Microsoft Foundry Hosted Agents networking documentation against empirical BC Gov ALZ guardrails reveals five hard requirements:

### 3.1 Current Foundry Account Kind & Policy Blocker
- **Required resource kind:** `Microsoft.CognitiveServices/accounts` with `kind = "AIServices"` and a child Foundry project. Classic hub-based Azure ML Workspaces (`Microsoft.MachineLearningServices/workspaces`) do **not** support Foundry Agent Service or Hosted Agents.
- **ALZ Policy Blocker:** Management-group policy **`Deny deployment of selected Azure AI Services`** blocks creating `AIServices` accounts in spoke subscriptions even with `public_network_access_enabled = false`. Resolution requires either:
  1. Hub-managed enablement (`ai_agent.enabled = true`) on the tenant's project inside the shared BC Gov AI Services Hub, **or**
  2. A formal **Azure Policy exemption** allowing a dedicated, private Zone 1 Foundry account in the Front Door ALZ spoke.

### 3.2 Standard Setup (BYO Private Data Resources) & VNet Injection
- **Standard Setup Mandatory:** Basic setup uses Microsoft-managed multitenant storage/search and does not support full private VNet injection. Protected B requires **Standard setup** with customer-owned, private-endpoint-backed:
  - **Azure Storage Account** (`public_network_access_enabled = false`)
  - **Azure AI Search** (`public_network_access_enabled = false`)
  - **Azure Cosmos DB** (`public_network_access_enabled = false`)
- **Account-Creation-Time VNet Binding:** Outbound VNet injection for Hosted Agents **must be configured when the Foundry account is initially created**. It cannot be added to or modified on an existing Foundry account later.
- **Delegated Subnet Sizing & Placement:**
  - Must reside in the **platform-provisioned, hub-peered ALZ spoke VNet** (creating team VNets is forbidden by ALZ policy).
  - Must be dedicated exclusively to the Foundry account (cannot be shared across multiple Foundry accounts or with a separate ACA environment) and delegated to **`Microsoft.App/environments`**.
  - Must use RFC 1918 private address space (no public IPs) and be created atomically with its NSG (`azapi_resource` pattern in ALZ).
  - **CIDR Sizing:** Minimum supported is **`/27`** (usable for dev/test spikes, though tight during platform upgrades and rollouts). Microsoft recommends **`/24` or larger** for production workloads. Notably, Hosted Agent sessions share subnet IPs via VM-isolated sandboxes rather than consuming 1 IP per session, but upgrade headroom and project networking components still require careful IP budgeting against the spoke's `/24` allocation (coordinated with `WP-01`).
- **Private Endpoints & Hub DNS:**
  - Private Endpoints are required for Foundry (`privatelink.services.ai.azure.com`, `privatelink.openai.azure.com`, `privatelink.cognitiveservices.azure.com`), ACR (`privatelink.azurecr.io`), Storage (`privatelink.blob.core.windows.net`), Cosmos DB (`privatelink.documents.azure.com`), AI Search (`privatelink.search.windows.net`), and Key Vault (`privatelink.vaultcore.net`).
  - Per ALZ convention, Terraform Private Endpoint resources must include `lifecycle { ignore_changes = [private_dns_zone_group] }` because Hub Azure Policy attaches the centralized Private DNS zone groups.

### 3.3 Private ACR Support & the `2026-06-25` Cutoff
- **Cutoff Date:** Microsoft Learn specifies that **only Foundry projects created after June 25, 2026** support pulling Hosted Agent images from a **private Azure Container Registry** (`publicNetworkAccess: Disabled`). Projects created on or before June 25, 2026 require a publicly reachable ACR, which violates BC Gov ALZ guardrails.
- **Authentication Requirements:**
  - The Foundry project's **system-assigned managed identity** performs the container image pull and must hold the **`AcrPull`** RBAC role on the private ACR.
  - The ACR must have `azureADAuthenticationAsArmPolicy` set to **`enabled`** so Entra ID authentication is accepted.
  - Because `publicNetworkAccess` is disabled on the ACR, CI/CD builds and `azd up` / image-push deployments must run inside the VNet (via a self-hosted GitHub Actions runner on a jumpbox/ACA job or Bastion tunnel).

### 3.4 Canadian Region Availability & FOIPPA s.30.1 Residency
- **Foundry Hosted Agents Regions:** Both **`canadacentral`** and **`canadaeast`** are listed in Microsoft Learn as supported regions for Foundry Agent Service and Hosted Agents.
- **Critical FOIPPA s.30.1 Distinction (Runtime vs. Model Inference):** Deploying Hosted Agents, Storage, AI Search, and Cosmos DB in `canadacentral` keeps agent compute and state in Canada—**but does not automatically guarantee Canadian model inference**. As observed in the November 2026 Hub experiment, all tenant OpenAI deployments in the shared Hub were **`GlobalStandard`** (which may route inference outside Canada). Before any Zone 1 or Zone 2 production pilot with real citizen input (`WP-03`), model deployments must be pinned to **Regional `Standard`** (or Canada-pinned PTU/DataZone equivalent) in `canadacentral` / `canadaeast`, alongside Foundry Zero-Data-Retention / abuse-monitoring opt-out verification.

---

## 4. Identity, RBAC & Trust Zones

### 4.1 Two Distinct Identities in Hosted Agents
A common architectural pitfall is conflating the **project's infrastructure identity** with the **agent's runtime identity**:

| Identity | Scope | Lifecycle | Intended RBAC / Use |
|---|---|---|---|
| **Foundry Project System-Assigned Managed Identity** | Foundry project (control/infra plane) | Created with Foundry project | Infrastructure operations: **`AcrPull`** on private ACR, access to project BYO Storage / Cosmos DB / AI Search |
| **Per-Agent Microsoft Entra Agent Identity** | Individual Hosted Agent (runtime data plane) | Auto-provisioned & managed by Foundry Agent Service from an **Agent Identity Blueprint** | Runtime data-plane calls: Foundry model inference, APIM `/mcp` tool calls, outbound A2A calls, Entra sign-in log auditing |

### 4.2 Entra Agent Identity Blueprints per Trust Zone (Zone 1 / 2 / 3)
Microsoft Entra Agent ID introduces **`agentIdentityBlueprint`** as a first-class security template:
- Credentials/federated identity settings live on the **Blueprint**, not as secrets inside individual agent containers.
- Each deployed Hosted Agent receives a distinct `Agent ID` service principal with independent permissions and Entra sign-in audit trails.
- **BC Gov Trust-Zone Enforcement (`00-start-here.md` invariant):**
  - **Zone 1 (Public / Anonymous Citizen):** Dedicated Zone 1 Blueprint granting *only* read-only public RAG Search, public `/mcp` APIM products, and Zone 1 model endpoints. Zero access to Zone 2 citizen stores or Zone 3 internal Graph/SharePoint.
  - **Zone 2 (Authenticated Citizen):** Dedicated Zone 2 Blueprint in an isolated Zone 2 Foundry project/environment, permitted to invoke Zone 2 APIM `/mcp` tools only when paired with verified citizen delegation context.
  - **Zone 3 (Internal BC Gov Employee):** Dedicated Zone 3 Blueprint authorized for internal employee tools and Microsoft 365 / Teams Activity channel publishing.
  - Enforcing separate Blueprints + APIM JWT audience/claim validation ensures trust boundaries are enforced **outside LLM prompts**.

### 4.3 User Delegation (OBO) & Entra External ID (BCSC OIDC)
Foundry documents two patterns for calling downstream APIs on behalf of a signed-in user:
1. **Foundry-Managed Tool Delegation (Preferred for Zone 3 / Workforce Entra ID):** Foundry Toolbox / managed connections handle OAuth OBO token exchange outside custom container code.
2. **Application-Managed Token Forwarding (`x-client-*` headers):**
   - The Foundry gateway strips standard `Authorization`, `Cookie`, and `Host` headers by default.
   - For Hosted Agents using container protocol **`2.0.0`+**, a trusted BFF can forward an application-acquired user token via **`x-client-*`** custom headers (e.g., `x-client-citizen-token`).
   - Requires the calling BFF workload identity to hold `Foundry Agent Consumer` plus the explicit data action `Microsoft.CognitiveServices/accounts/AIServices/agents/endpoints/UserIdentityImpersonation/action`.
   - Tokens must be handled strictly in deterministic container code—never injected into prompts, conversation history, logs, or traces—and are not automatically refreshed by Foundry.
- **Zone 2 Cross-Tenant Risk (`WP-05`):** BC Services Card (BCSC) OIDC authenticates citizens via **Microsoft Entra External ID** (a separate external tenant), whereas Entra Agent Identity Blueprints reside in the **BC Gov workforce Entra ID tenant**. Cross-tenant Entra OBO between Entra External ID user tokens and workforce Entra Agent IDs remains an **unverified boundary** that must be tested in the `WP-05` 2-day identity spike—with **BC-owned RFC 8693 sender-constrained transaction tokens** (forwarded via `x-client-*` or validated at APIM) retained as the explicit fallback.

---

## 5. Billing, Scaling & Operational Trade-Offs vs. ACA Plan B

### 5.1 Compute Billing Model & Idle-Time Cost Trap
Unlike Prompt Agents (which carry no platform hosting surcharge beyond model tokens and tools), **Hosted Agents bill hourly based on the container's *allocated* vCPU and memory per active session** (e.g., `0.5 vCPU / 1 GiB` or `1 vCPU / 2 GiB` pairs):

- **Per-Session Scaling:** Each concurrent `agent_session_id` runs its own VM-isolated sandbox. 100 concurrent active citizen sessions = 100 allocated sandboxes.
- **Idle Time Before Suspension Is Billed:** After a turn finishes, the sandbox stays warm—and **continues accruing vCPU/memory charges**—until the configured idle timeout (2–240 minutes, default 15 minutes) expires and Foundry suspends the compute. Once suspended, compute charges drop to $0 while `$HOME` persists.
- **Contrast with ACA Plan B (Consumption):** A single stateless FastAPI/MAF container replica on Azure Container Apps (`0.5–1 vCPU`) can multiplex **dozens of concurrent I/O-bound citizen turns** (waiting on LLM/APIM HTTP calls) simultaneously, scaling horizontally on HTTP concurrency and scaling to zero (or 1 warm replica) with predictable cost.
- **Architectural Implication for BC Gov Front Door:**
  - For the **high-volume, short-turn Zone 1 Front Door router**, per-session VM sandboxes with a 15-minute default idle timeout could produce significant idle-compute overhead compared to stateless ACA replicas. Setting idle timeout near the **2-minute minimum** reduces idle burn at the cost of more frequent sandbox rehydration.
  - Conversely, for **stateful specialist agents** needing isolated `$HOME` workspaces, file uploads, or multi-step autonomous execution, per-session VM isolation is a major security and engineering advantage over building custom isolation on ACA.

### 5.2 Cold Start, Session Lifecycle & Operational Controls
- **Cold Start & Rehydration:** Creating a brand-new session provisions a VM-isolated sandbox and starts the container; resuming a suspended session rehydrates `$HOME` without full state reconstruction, but still incurs sandbox wake-up latency that must be measured against the `WP-03` **p95 ≤ 8s** SLO.
- **Session Cleanup:** Sessions persist up to 30 days. For Zone 1 anonymous citizens (where FOIPPA s.27(2) and data-minimization rules prohibit retaining unconsented personal text), the Front Door BFF should explicitly delete/expire ephemeral sessions after conversation close (or avoid writing citizen payloads to `$HOME`) rather than relying on the 30-day default retention.

### 5.3 Observability (Application Insights / OpenTelemetry) & Defender for Cloud
- **OpenTelemetry (OTel):** Foundry Agent Service natively emits OpenTelemetry traces and metrics (`invoke_agent`, `execute_tool`, model calls) to **Azure Monitor Application Insights** (billed per GB ingested/retained in Log Analytics) or custom OTLP collectors. In BC Gov ALZ, PII-free telemetry hygiene must be enforced so citizen prompt/response bodies are redacted or omitted from trace attributes unless explicitly authorized for Zone 2 audit.
- **Microsoft Defender for Cloud (AI Threat Protection):** Provides runtime threat detection for Foundry generative AI workloads (indirect prompt injection / XPIA via tools or files, data leakage, unauthorized MCP tool usage, memory poisoning) and posture recommendations (e.g., human-in-the-loop approvals on high-risk MCP tools), integrating with **Microsoft Agent 365** for enterprise posture governance (targeted for `WP-06`). Defender for Cloud billing uses unified **Defender Workload Units (DWUs)** / per-resource plans rather than raw vCPU meters.

---

## 6. Decision Matrix: Hub-Hosted vs. Spoke Self-Hosted (Exemption) vs. ACA Plan B

| Evaluation Criterion | Option A: Hub-Hosted Foundry Hosted Agents (Shared BC Gov AI Services Hub) | Option B: Spoke Self-Hosted Foundry Hosted Agents (ALZ Policy Exemption) | Option C: Self-Hosted Azure Container Apps (ACA Plan B) |
|---|---|---|---|
| **Available Today in BC Gov ALZ (Nov 2026)?** | **No** (`ai_agent.enabled = false`, `/api/projects` not routed) | **No** (blocked by `Deny deployment of selected Azure AI Services`) | **Yes — Validated** (`small-claims-agent-app` running in private ALZ) |
| **Governance & Policy Friction** | Low once Hub enables it; depends entirely on Hub team roadmap | Medium–High (requires formal Policy Exemption + OCIO/Hub sign-off) | Low (uses standard approved ALZ ACA + private ACR + Key Vault patterns) |
| **Private ACR (`2026-06-25` Cutoff)** | Must verify Hub tenant project was created **after 2026-06-25** and grants `AcrPull` | Guaranteed (newly provisioned spoke `AIServices` project is post-cutoff) | Native (`AcrPull` via ACA UAMI; no cutoff dependency) |
| **VNet & Subnet Impact** | Managed in Hub VNet (must verify private APIM/spoke reachability) | Requires dedicated `/27` (dev) or `/24` (prod) `Microsoft.App/environments` subnet in spoke VNet at creation time | Uses existing spoke ACA environment (`internal_load_balancer_enabled = true`, `ingress.external_enabled = true`) |
| **BYO Data Resources** | Hub-managed or opt-in (must confirm tenant isolation for Protected B) | Full spoke ownership (BYO private Storage, AI Search, Cosmos DB in Standard setup) | Full spoke ownership (BYO private Storage, AI Search, Cosmos DB) |
| **Protocols (`Responses`, `A2A`, `MCP`)** | Native Foundry gateway (`Responses`, `Invocations`, `A2A v1.0`, `Activity`) | Native Foundry gateway (`Responses`, `Invocations`, `A2A v1.0`, `Activity`) | Implemented in app code via **Microsoft Agent Framework (MAF)** / FastAPI |
| **Canary / Traffic Splitting** | Not native (100% cutover per endpoint; must split in APIM/AFD) | Not native (100% cutover per endpoint; must split in APIM/AFD) | **Native ACA revision traffic splitting** |
| **Cost Profile (Zone 1 High-Concurrency)** | Higher risk (per-session allocated vCPU/mem + idle window before suspend) | Higher risk (per-session allocated vCPU/mem + idle window before suspend) | **Lowest & most predictable** (multi-tenant HTTP concurrency per replica) |
| **Entra Agent ID & Agent 365** | Native auto-provisioned Entra Agent ID + Blueprints | Native auto-provisioned Entra Agent ID + Blueprints | Manual Entra app registration / UAMI (no native Foundry Agent ID auto-provisioning) |
| **Best Architectural Fit** | Zone 3 internal agents or Hub-standardized ministry specialists once Hub enables Agent Service | Production Zone 1/2 stateful specialist agents requiring VM-isolated sandboxes & Entra Agent ID | **Immediate `WP-02` spike runtime** AND strong long-term candidate for the **stateless Front Door router** |

### Concrete Actions & Questions for `WP-01A` and `WP-02`

#### For `WP-01A` (AI Services Hub & ALZ Enablement Gate)
1. **Confirm Hub Foundry Project Lineage & Enablement:** Ask the AI Services Hub team whether tenant Foundry projects are `AIServices` kind created **after 2026-06-25**, whether `ai_agent.enabled = true` and `Foundry User` RBAC are on a concrete Q1/Q2 roadmap, and whether Hub-managed VNet injection supports private spoke ACR (`AcrPull`) and spoke APIM `/mcp` egress.
2. **Prepare Spoke Policy Exemption Package (Fallback to Option B):** If the Hub will remain a model/gateway host only, prepare an exemption request for `Deny deployment of selected Azure AI Services` scoped to a single Zone 1 `canadacentral` Foundry account configured at creation time with Standard setup (BYO private Storage, AI Search, Cosmos DB), a dedicated `/27` (spike) or `/24` (pilot) `Microsoft.App/environments` subnet, and private ACR.
3. **Resolve Hub Model Residency & Gateway Policies:** Confirm Regional `Standard` (Canada-pinned) model deployments to replace `GlobalStandard` for FOIPPA s.30.1, and request a fix/exemption for `pii-anonymization.xml` if Prompt Agents or native `/openai/v1/responses` calls will traverse the Hub APIM.
4. **Budget Subnet CIDRs (`WP-01` Coordination):** Because a spoke Foundry Hosted Agents account requires its own dedicated `Microsoft.App/environments` subnet (separate from the ACA subnet), factor a `/27` (dev) or `/24` (prod) block into the `WP-01` IP subnet budget and second-`/24` Public Cloud Service Request.

#### For `WP-02` (Stage 0 3-Day Compatibility Spike)
1. **Default to ACA Plan B with a Swappable Hosting Seam:** Do not let `WP-02` block on Hub enablement or Policy Exemption turnaround. Build the Front Door and the minimum evidence-selected specialists using **Microsoft Agent Framework (MAF)** behind a clean transport/hosting adapter (exposing `/bcgovhealthcheck`, A2A v1.0 JSON-RPC, and APIM `/mcp` tool calls) so the exact same container image can run on **ACA Plan B today** and port to **Foundry Hosted Agents** (`PORT=8088`, `azure-ai-agentserver-*`) with zero business-logic rewrite.
2. **Explicitly Benchmark `Q1–Q6` Against Hosted Agents When Unblocked:** Once Option A or B is unlocked, run a targeted follow-up benchmark measuring:
   - Sandbox cold-start and post-suspension rehydration latency vs. the **p95 ≤ 8s** SLO (`WP-03`).
   - Effective hourly vCPU/memory cost at 2-minute vs. 15-minute idle timeouts under simulated Zone 1 traffic bursts vs. ACA consumption replicas.
   - End-to-end private VNet egress from the VM-isolated sandbox to spoke APIM (`/mcp`), private Hub APIM (`/openai/v1/chat/completions`), and private AI Search.
   - Explicit session cleanup behavior to guarantee zero unconsented Zone 1 citizen text persists in `$HOME`.

---

## Sources

### Microsoft Learn (Official Documentation, verified November 2026)
- **Hosted agents in Microsoft Foundry Agent Service:** <https://learn.microsoft.com/en-us/azure/foundry/agents/hosted-agents>
- **Agent identity concepts in Microsoft Foundry (Entra Agent ID & Blueprints):** <https://learn.microsoft.com/en-us/azure/foundry/agents/agent-identity-concepts>
- **Use Microsoft Entra Agent ID with Microsoft Foundry:** <https://learn.microsoft.com/en-us/azure/foundry/agents/how-to-use-agent-id>
- **Forward application-acquired user tokens to hosted-agent code (`x-client-*` / OBO):** <https://learn.microsoft.com/en-us/azure/foundry/agents/how-to-forward-user-tokens>
- **Foundry Agent Service — Virtual network injection, Standard setup, subnet sizing, private ACR (`2026-06-25` cutoff), sessions, protocols, regional availability, and pricing:** Microsoft Learn Azure Foundry Agent Service documentation tree (<https://learn.microsoft.com/en-us/azure/foundry/agents/>)
- **Azure API Management AI Gateway — Remote MCP Server Exposure & Governance:** Microsoft Learn Azure API Management documentation (<https://learn.microsoft.com/en-us/azure/api-management/>)
- **Microsoft Defender for Cloud — AI Threat Protection & Defender Workload Units:** Microsoft Learn Defender for Cloud documentation (<https://learn.microsoft.com/en-us/azure/defender-for-cloud/>)
- **Azure Monitor Application Insights — OpenTelemetry Tracing & Pricing:** Microsoft Learn Azure Monitor documentation (<https://learn.microsoft.com/en-us/azure/azure-monitor/>)

### Internal Architecture Workbench References
- [00-start-here.md](../00-start-here.md) — BC Gov AI Front Door target architecture and invariants
- [alz-ai-hub-experiment-2026-11.md](alz-ai-hub-experiment-2026-11.md) — Empirical BC Gov ALZ & AI Services Hub experiment findings (Nov 2026)
- [wp-01a-alz-ai-hub-enablement.md](../work-packages/wp-01a-alz-ai-hub-enablement.md) — Pre-spike ALZ & AI Hub enablement gate
- [work-packages/README.md](../work-packages/README.md) — TOGAF work packages (`WP-01` through `WP-06`)
