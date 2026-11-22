# Solution Deployment Architecture: ACA Plan B + MAF 1.0 in BC Gov Azure Landing Zone

> **Editable Mermaid source:** [diagrams/aca-maf-plan-b-alz-deployment.mmd](../../diagrams/aca-maf-plan-b-alz-deployment.mmd)
>
> **Status:** Active immediate deployment baseline (`WP-01B` / `WP-02`), grounded in the [November 2026 ALZ & AI Services Hub experiment](../../research/alz-ai-hub-experiment-2026-11.md), [MAF 1.0 Deep Dive](../../research/microsoft-agent-framework-maf.md), [Foundry Hosted Agents Deep Dive](../../research/foundry-hosted-agents-deep-dive.md), and [Microsoft Decision 1.1 Research](../../research/microsoft-decision-1-1-routing.md).

## 1. Deployment Diagram (BC Gov Azure Landing Zone)

```mermaid
flowchart TB
    %% Developer / Operator & Citizen Access
    subgraph Access["Access &amp; Delivery Entry Points"]
        direction LR
        Dev["<b>Developer Workstation</b><br/>Entra MFA + Bastion SSH Tunnel<br/>(localhost:9000 / 9001)"]
        CI["<b>GitHub Actions CI/CD</b><br/>Entra OIDC Federated Identity<br/>pip-compile, hadolint, trivy, pytest"]
        Citizen["<b>Citizens &amp; External Agents</b><br/>(Stage 1+ via AFD Premium + WAF<br/>Private Link + /bcgovhealthcheck)"]
    end

    %% BC Gov Azure Landing Zone
    subgraph ALZ["BC Gov Azure Landing Zone — Protected B Aligned (Canada Central)"]
        subgraph HubVNet["Platform-Managed Hub VNet / vWAN"]
            direction LR
            HubDNS["<b>Hub DNS Resolver</b><br/>Central privatelink.* Zones<br/>(Policy-Managed A Records)"]
            HubFW["<b>Azure Firewall / NVA</b><br/>&amp; ExpressRoute / 3PG"]
        end

        subgraph SpokeVNet["Platform-Provisioned Spoke VNet (*-vwan-spoke — No Team VNets, Atomic Subnet+NSGs)"]
            subgraph BastionZone["Private Operator Access Subnets"]
                direction LR
                Bastion["<b>Azure Bastion Standard</b><br/>Entra MFA Native Tunnel"]
                Jumpbox["<b>Jumpbox VM (snet-vm)</b><br/>SOCKS / Loopback SNI+Host Proxy<br/>(Deallocated Off-Hours)"]
            end

            subgraph ACASubnet["Private Container Apps Environment (internal_load_balancer_enabled = true)"]
                ILB["<b>Private ILB VIP</b><br/>Routes by TLS SNI + Host Header<br/>(ingress.external_enabled = true)"]

                subgraph SCA["Small Claims V2 Specialist — MAF 1.0 (WP-01B, Verified Today)"]
                    direction TB
                    SCA_Host["<b>hosts/:</b> FastAPI + BC Sans React UI<br/>POST /api/chat, /api/render, /bcgovhealthcheck<br/>Opt-in A2A (A2A_ENABLED, message/send, not yet peer-tested) | Foundry PORT=8088 adapter (not deployed)"]
                    SCA_Core["<b>core/:</b> MAF 1.0 WorkflowBuilder + RuleTurnGate<br/>FileAgentSkillsProvider (AGENT.md / SKILL.md)<br/>Deterministic PDF Boundary (0 LLM Hops)"]
                    SCA_Client["<b>clients/:</b> AzureOpenAIChatClient<br/>(Swappable to Responses / Decision 1.1)"]
                    SCA_Host --> SCA_Core --> SCA_Client
                end

                subgraph FD["BC.Gov Front Door Router — MAF 1.0 (WP-02 Spike)"]
                    direction TB
                    FD_Core["<b>core/:</b> Hybrid WorkflowBuilder<br/>Rules + AI Search Top-K + TurnGate<br/>&lt;= 2 LLM Hops, A2A delegation (target v1.0)"]
                    FD_Client["<b>clients/:</b> AzureOpenAIChatClient<br/>+ MCPStreamableHTTPTool"]
                    FD_Core --> FD_Client
                end
            end

            subgraph PESubnet["Private Endpoints Subnet (public_network_access_enabled = false, ignore private_dns_zone_group)"]
                direction LR
                ACR["<b>Private ACR (PE)</b><br/>Pinned Images Only<br/>(Public Registries Blocked)"]
                KV["<b>Spoke Key Vault (PE)</b><br/>Managed Identity Read<br/>Enforce-GR-KeyVault (90d Expiry)"]
                Search["<b>Azure AI Search (PE)</b><br/>Level-1 Manifests &amp; RAG<br/>(WP-02 / Stage 1)"]
                Blob["<b>Azure Storage (PE)</b><br/>Signed SKILL.md Bundles<br/>(Key Vault Asymmetric Verify)"]
                SpokeAPIM["<b>Spoke APIM /mcp + Functions</b><br/>Deterministic Tools (WP-02+)<br/>payloadBytes=0, &lt;=15s CRL"]
            end

            Obs["<b>Azure Monitor / App Insights</b><br/>OpenTelemetry (enable_sensitive_data=False)<br/>W3C traceparent, Zero Prompt/PII Logging"]
        end
    end

    %% Shared BC Gov AI Services Hub
    subgraph AIHub["BC Gov Shared AI Services Hub (Canada East — Separate Hub Subscription)"]
        HubAPIM["<b>Hub APIM Private Endpoint</b><br/>ai-services-hub-env-apim.azure-api.net<br/>(privatelink 10.x — Skips Public WAF 403)"]
        HubChat["<b>Working Today: /openai/v1/chat/completions</b><br/>gpt-5.6-luna, gpt-4.1-mini, Doc Intelligence<br/>(Currently GlobalStandard — Confirm Regional Standard)"]
        HubBlocked["<b>Requested / Blocked (WP-01A)</b><br/>1. /openai/v1/responses (pii-anonymization.xml 400)<br/>2. Microsoft Decision 1.1 (/providers/microsoft/v1/systemone)<br/>3. Foundry Hosted Agents (ai_agent.enabled=false)<br/>   or Spoke Exemption (post-2026-06-25 ACR + /27+ Subnet)"]
    end

    %% Flows
    Dev -- "Bastion Tunnel" --> Bastion --> Jumpbox -- "SNI + Host HTTPS" --> ILB
    Citizen -. "Stage 1+ Private Link" .-> ILB
    CI -- "OIDC Image Push" --> ACR
    ILB --> SCA_Host
    ILB -. "WP-02" .-> FD_Core
    FD_Core -. "A2A (target v1.0 SendMessage)" .-> SCA_Host

    ACR -. "Managed Identity AcrPull" .-> ACASubnet
    ACASubnet -- "Managed Identity / PE" --> KV
    FD_Core -. "PE (WP-02)" .-> Search
    FD_Core -. "PE (WP-02)" .-> Blob
    FD_Client -. "MCP Streamable HTTP" .-> SpokeAPIM

    SCA_Client -- "Private APIM /chat/completions" --> HubAPIM
    FD_Client -. "Private APIM (WP-02)" .-> HubAPIM
    HubAPIM --> HubChat
    HubAPIM -. "Pending WP-01A" .-> HubBlocked

    SpokeVNet <--> HubDNS
    SpokeVNet <--> HubFW
    ACASubnet -- "OTel Telemetry (No PII)" --> Obs

    %% Styling
    classDef access fill:#EBF5FB,stroke:#2E86C1,stroke-width:1.5px,color:#1B4F72
    classDef hub fill:#F4F6F7,stroke:#5D6D7E,stroke-width:1.5px,color:#212F3C
    classDef aca fill:#EAFAF1,stroke:#28B463,stroke-width:1.5px,color:#145A32
    classDef pe fill:#F5EEF8,stroke:#8E44AD,stroke-width:1.5px,color:#4A235A
    classDef aihub fill:#FEF9E7,stroke:#D4AC0D,stroke-width:1.5px,color:#7D6608
    classDef blocked fill:#FDEDEC,stroke:#CB4335,stroke-width:1.5px,stroke-dasharray: 5 5,color:#78281F

    class Dev,CI,Citizen access
    class HubDNS,HubFW,Bastion,Jumpbox hub
    class ILB,SCA_Host,SCA_Core,SCA_Client,FD_Core,FD_Client aca
    class ACR,KV,Search,Blob,SpokeAPIM,Obs pe
    class HubAPIM,HubChat aihub
    class HubBlocked blocked

    style Access fill:#F8FBFE,stroke:#AED6F1,stroke-width:1px
    style ALZ fill:#FBFCFC,stroke:#808B96,stroke-width:1.5px
    style HubVNet fill:#F8F9F9,stroke:#AEB6BF,stroke-width:1px
    style SpokeVNet fill:#F6FCF8,stroke:#82E0AA,stroke-width:1.5px
    style ACASubnet fill:#EBF9F0,stroke:#28B463,stroke-width:1px
    style SCA fill:#FFFFFF,stroke:#28B463,stroke-width:1px
    style FD fill:#FFFFFF,stroke:#58D68D,stroke-width:1px,stroke-dasharray: 4 4
    style PESubnet fill:#FBF8FD,stroke:#D2B4DE,stroke-width:1px
    style AIHub fill:#FEFDF5,stroke:#F9E79F,stroke-width:1.5px
```

> **Reading the diagram:** solid arrows are exercised in TEST (Bastion/jumpbox access, ACR push, ILB ingress, Hub `/chat/completions`); the telemetry arrow is still a `WP-01B`+ target. Dotted arrows are `WP-02` targets or adapters. The Foundry host is optional and not deployed. The A2A host handles `message/send` today, while Foundry hosted A2A expects v1.0 `SendMessage` ([hosting profiles §2.1–2.2](../technologies/hosting-profiles-aca-vs-foundry.md)).

---

## 2. Deployed Component & Guardrail Matrix

| Layer / Component | Azure / Tech Piece | Status | Key BC Gov ALZ Guardrail or Portability Seam |
|---|---|---|---|
| **Runtime Host** | Azure Container Apps (`ACA Plan B`) | **Live / Verified** | Private environment (`internal_load_balancer_enabled = true`) + app `ingress.external_enabled = true` (otherwise Envoy returns `404`), `GET /bcgovhealthcheck` (`200`), multi-app routing via TLS SNI + `Host` header. |
| **Agent Framework** | **Microsoft Agent Framework (MAF 1.0, Python)** | **Live on ACA (TEST); Foundry and A2A hosts are adapters, not deployed** | 3-layer seam (`core/`, `clients/`, `hosts/`): `core/` has zero FastAPI/ACA/Foundry imports, native `FileAgentSkillsProvider` (`SKILL.md`), deterministic `WorkflowBuilder`, and drop-in Foundry Hosted Agent entrypoint (`PORT=8088`). |
| **Hybrid Turn Gating** | `RuleTurnGate` → **Microsoft Decision 1.1** | **Rule Today; 1.1 Requested (`WP-01A`)** | Routes turns to deterministic code/validation (0 LLM hops), scoped MCP tools, LLM clarification, or human escalation. Decision 1.1 (`/providers/microsoft/v1/systemone`, ~123 ms, $0 output tokens) drops in behind the same `TurnGate` protocol once Hub-enabled. |
| **Model Gateway** | BC Gov Shared **AI Services Hub** (Private APIM) | **Chat Live; Responses/Agents Blocked (`WP-01A`)** | Reached privately via `ai-services-hub-<env>-apim.azure-api.net` (`privatelink`, avoiding public App Gateway WAF `403`). `/openai/v1/chat/completions` works today; `/openai/v1/responses` (`pii-anonymization.xml` 400), Decision 1.1, Regional `Standard` residency, and Foundry Agent Service are tracked in `WP-01A`. |
| **Container Supply Chain** | Private Azure Container Registry (PE) + GitHub OIDC | **Live / Verified** | `public_network_access_enabled = false`, Managed Identity `AcrPull`, `hadolint`/`trivy`/`pip-compile` gates. Public container registries are blocked. |
| **Secrets & Signing** | Spoke Azure Key Vault (PE) | **Live / Verified** | Managed Identity access only; all secret writes MUST set explicit expiry dates per `Enforce-GR-KeyVault` (90-day pattern). |
| **Developer Private Access** | Azure Bastion Standard + Jumpbox VM | **Live / Verified** | Entra MFA SSH tunnel (`-D` SOCKS + local SNI/`Host` proxy or jumpbox loopback systemd proxy on `127.0.0.1:8081`). Deallocate jumpbox when idle. |
| **Observability** | Azure Monitor / App Insights (OpenTelemetry) | **Target (`WP-01B`+)** | MAF defaults to `enable_sensitive_data=False` (zero prompt/citizen PII body logging); W3C `traceparent` across A2A and MCP (`_meta`). |
| **Network & DNS** | Platform Spoke VNet + Hub DNS Resolver | **Enforced by Policy** | Never create team VNets; atomic subnet + NSG via `azapi_resource`; `lifecycle { ignore_changes = [private_dns_zone_group] }` on all Private Endpoints; Canadian regions only (`canadacentral` / `canadaeast`). |

## Technology Profiles Referenced

[MAF 1.0](../technologies/microsoft-agent-framework.md) • [Hosting profiles](../technologies/hosting-profiles-aca-vs-foundry.md) • [Decision 1.1](../technologies/microsoft-decision-1-1.md) • [AI Services Hub](../technologies/bc-gov-ai-services-hub.md) • [APIM AI Gateway](../technologies/azure-api-management-ai-gateway.md) • [Observability](../technologies/azure-monitor-opentelemetry-observability.md) • [Private ACR](../technologies/private-acr-container-supply-chain.md)
