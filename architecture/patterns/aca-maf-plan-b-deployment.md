# Solution Deployment Architecture: ACA Plan B + MAF 1.0+

> **Status — 2026-11-24:** Proposed hardened deployment baseline. The [November experiment](../../research/alz-ai-hub-experiment-2026-11.md) establishes synthetic TEST connectivity; the [Justice security review](../../../JAG-CSO-Assistant/docs/reviews/security-index.md) leaves production controls open. This pattern does not certify or change deployed apps.
>
> **Decision:** [ADR-016](../../adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity). **Editable diagram:** [aca-maf-plan-b-alz-deployment.mmd](../../diagrams/aca-maf-plan-b-alz-deployment.mmd).

## 1. Target deployment path

```mermaid
flowchart TB
    Citizen["Citizen / external agent"]
    Edge["Approved WAF edge
AFD private origin or regional Application Gateway
Topology and TLS termination: Q3 / Q7"]
    APIM["Zone APIM
Authentication, admission and protocol policy"]
    subgraph Spoke["Platform-provisioned hub-peered spoke VNet"]
        ILB["Internal ACA environment
Public network access disabled
App external ingress only within private boundary"]
        Host["hosts/
Trusted identity, limits, composition, cancellation"]
        Core["core/
Typed contracts and deterministic gates
Optional bounded MAF reasoning"]
        Clients["clients/
Injected model / registry / tool adapters"]
        ToolGW["Zone APIM /mcp
Per-tool and caller authorization"]
        Tools["Private tools / APIs
Resource authorization and idempotency"]
        Data["Private Search / Blob / Cosmos / PostgreSQL
Zone-isolated, least-privilege access"]
        KV["Private Key Vault
Fail-closed secrets and signing"]
        ACR["Private ACR
Approved image digest"]
        Audit["Restricted audit / metadata telemetry
No prompts, tokens or personal payloads"]
    end
    Hub["Shared AI Services Hub private gateway
Chat completions observed in TEST
Canadian model processing: WP-01A gate"]
    Gov["Agent 365
Approved metadata only
Asynchronous governance, no per-turn dependency"]
    CI["Private runner
SHA-pinned GitHub Actions + scoped OIDC"]
    Operator["Operator via Bastion / loopback proxy
Verified SSH key and HTTPS certificate/SNI"]
    Static["Independent versioned public fallback
No model or registry dependency"]
    Citizen --> Edge --> APIM
    APIM -->|"Private origin + authenticated workload"| ILB
    ILB --> Host --> Core
    Host -. "Inject adapters" .-> Clients
    Core -->|"Abstract ports"| Clients
    Clients --> ToolGW --> Tools --> Data
    Clients --> Data
    Clients --> Hub
    Host --> KV
    Host --> Audit
    CI --> ACR
    ACR -->|"Managed-identity pull by digest"| ILB
    Operator -->|"Operator auth still required"| ILB
    Audit -. "Field-allowlisted export, gated" .-> Gov
    Edge --> Static

```

All arrows describe the target. Observed TEST paths are documented in the experiment; dotted arrows identify injection or asynchronous governance, not security exemptions. The diagram's `core → clients` flow is a runtime call through an abstract port; `core/` must not import `clients/`.

Anonymous citizens access an approved public service at the edge. Behind it, APIM authenticates to the private backend and supplies only validated caller context. Direct access to the public CAE hostname must fail; direct private access without the right identity must also fail. App `external_enabled=true` is required for private VNet callers when the environment uses an internal load balancer (ILB); it is not a reason to create a public environment. [Microsoft ingress/networking semantics](https://learn.microsoft.com/en-us/azure/container-apps/networking).

The exact AFD → APIM → ILB Private Link/VNet combination remains a SKU/region compatibility test. A supported ACA private-origin connection does not prove an arbitrary APIM chain. Regional Application Gateway WAF is the candidate if global edge processing or Tier B mutual TLS cannot meet requirements. Keep threat filtering and quotas on machine protocols while avoiding browser-only challenges. [Microsoft AFD/private ACA example](https://learn.microsoft.com/en-us/azure/container-apps/how-to-integrate-with-azure-front-door).

## 2. Required deployment controls

| Boundary | Control and evidence |
|---|---|
| Platform network | Existing platform VNet and allocated CIDRs; atomic subnet/NSG association; deny-by-default flows; hub-managed DNS; no PaaS public-access workaround. Budget subnets/Private Endpoint addresses for the selected SKU before provisioning |
| Ingress | WAF/APIM route only; private CAE; verify audience/issuer/principal/scopes and backend object authorization. Probe no-token, wrong-zone, wrong-audience and direct-backend requests |
| Runtime | `hosts/` composes injected `clients/` ports into transport-independent `core/`. Every enabled host runs deterministic gates and strict Pydantic validation. A2A v1.0/Foundry adapters remain gated until peer and failure tests pass |
| Workload identity | Separate image-pull, deploy and runtime permissions. Entra Agent Identity is explicitly provisioned and verified; MI is used for infrastructure access and, where supported, blueprint federation. No client-supplied identity header is trusted |
| Hub | Private route confirmed by Hub owner from ACA subnet; `OpenAIChatCompletionClient` for chat completions. Responses/Foundry/Decision availability remains `WP-01A`; never disable redaction globally or infer Canadian processing from the gateway location |
| TLS | Verify chain, hostname and SNI on ACA, Hub, gateway and operator proxy; trusted CA roots; no `--insecure` or `CERT_NONE`. Bind proxy to loopback; verify SSH host key. A working tunnel does not replace API authorization |
| Database | Private PostgreSQL, Entra-only authentication, runtime MI token refresh, `sslmode=verify-full`, current CA roots, pool pre-ping and least-privilege DML. Apply Justice DAS-121 physical-schema standards where relevant |
| Secrets | Private Key Vault, explicit expiry/rotation and least privilege. Missing critical secret or invalid AI-enabled configuration raises `RuntimeError` at startup in deployed TEST/production. No public/default signing key or secret in Terraform/image/logs |
| Delivery | Private ACR runtime and base images pinned by digest; hash-locked dependencies, non-root runtime, SBOM/provenance and scan evidence. Full SHA pins for GitHub Actions/reusable workflows; OIDC repo/environment subjects; private runner/state access; no deployment credentials for untrusted PR code |
| Observability | Explicit `enable_sensitive_data=False` plus export allowlist and synthetic canary tests across app, APIM, SDK, errors and telemetry. Bounded audit buffer; no personal filenames or raw subject identifiers in FinOps |

Detailed identity, database and delivery references are in [technology architecture §§5–7](../technology-architecture.md#5-production-topology-and-identity-enforcement-2026-11-24); runtime budgets and approvals are in [contracts-v0 §§7–9](../contracts-v0.md#7-bounded-request-and-execution-profile).

## 3. Health, fallback and release gates

`/health` and readiness reflect whether the configured application can serve safely. `/bcgovhealthcheck` remains 200 during an optional model outage while deterministic guidance works; it must not mask startup misconfiguration. A separate dependency signal and in-app circuit breaker select independent static fallback. The fallback has signed, versioned public content and no model/Search/Cosmos/Agent 365 dependency; publish and rollback procedures must work with immutable storage controls.

Before a real-citizen pilot, produce evidence of: private ingress/no bypass; invalid token and TLS rejection; current Canadian inference and provider retention approval; complete-before-truncation redaction; malformed-output refusal; deadline/429 exhaustion; expired/revoked skill and approval denial; duplicate-action protection; privacy-safe telemetry; representative load/fallback behavior; approved PIA/STRA/records and staffed escalation. Record exact image, package, policy and contract versions with results. Unexercised paths remain unverified.

`WP-01A` resolves platform/model prerequisites; `WP-01B` owns host parity and reference-specialist remediation; `WP-02` proves the gateway/identity combination; `WP-03` is production admission; `WP-05` owns citizen delegation and transactions. Migration must establish remote state and verify replacement privately before any teardown. This review performs no deployment or app/plugin remediation.
