# Technology Profile: Hosting Profiles — Azure Container Apps vs. Foundry Hosted Agents

> **Core Insight:** **ACA + MAF** and **Foundry Hosted Agents + MAF** are **not** competing ways to build an agent. They are **two Azure deployment profiles for running the exact same portable MAF 1.0 application**, with different operational responsibility boundaries.
>
> **Deep-Dive Evidence:** [research/foundry-hosted-agents-deep-dive.md](../../research/foundry-hosted-agents-deep-dive.md) • [research/alz-ai-hub-experiment-2026-11.md](../../research/alz-ai-hub-experiment-2026-11.md) • **Deployment Diagram:** [ACA Plan B + MAF 1.0 ALZ Deployment](../patterns/aca-maf-plan-b-deployment.md)

## 1. Two Deployment Profiles, One Portable Capability

```text
           YOUR DOMAIN CAPABILITY (e.g., Small Claims)
                              │
                   MAF 1.0 Workflow (core/)
        (TurnGate → StepValidator → ClarifyAgent + Skills)
                              │
               ┌──────────────┴──────────────┐
               ▼                             ▼
      hosts/fastapi_host.py        hosts/foundry_server.py
               │                             │
      Azure Container Apps        Microsoft Foundry Hosted Agents
      (Controlled PaaS — Today)   (Agent PaaS — Managed Sessions)
```

- **ACA + MAF** is like renting an empty facility in your own BC Gov Azure Landing Zone: you own the container, ingress (`internal_load_balancer_enabled = true`, `ingress.external_enabled = true`), `/bcgovhealthcheck`, scaling, identity wiring, and any session storage — giving you **maximum network/policy control and predictable stateless burst scaling today**.
- **Foundry Hosted Agents + MAF** is **Agent Platform as a Service**: Microsoft operates the dedicated agent endpoint, per-agent Entra Agent Identity, VM-isolated per-session sandbox (`$HOME`/`/files` persistence across turns), scaling, and immutable version lifecycle around your container. Python can host a native MAF `Workflow` directly via `agent-framework-foundry-hosting` (`ResponsesHostServer` / `InvocationsHostServer`) or `azure-ai-agentserver-agentframework` (`PORT=8088`).

## 2. Side-by-Side Comparison

| Dimension | ACA + MAF (`WP-01B` Verified Today) | Foundry Hosted Agents + MAF (`WP-01A` Gate) |
|---|---|---|
| **Agent/workflow code** | Your MAF 1.0 `core/` + `clients/` | **Exact same** MAF 1.0 `core/` + `clients/` |
| **HTTP/protocol host** | `hosts/fastapi_host.py` (+ opt-in `a2a_host.py`) | `hosts/foundry_server.py` (`Responses`, `Invocations`, `A2A`) |
| **Scaling & billing** | Dedicated Workload Profile / KEDA replicas (cost-predictable for high-concurrency stateless Zone 1 routing) | Hourly per active VM session's **allocated** vCPU/RAM *including idle time before suspension* (no native canary traffic splitting) |
| **Session state & files** | Application-managed (or stateless) | Built-in VM-isolated `$HOME`/`/files` persistence across turns |
| **Agent identity** | Managed Identity / custom Entra wiring | Auto-provisioned per-agent **Entra Agent Identity** (distinct from project MI) |
| **BC Gov ALZ readiness (Nov 2026)** | **Proven live** in TEST ALZ behind private ILB & private Hub APIM | Blocked by `Deny deployment of selected Azure AI Services` + Hub `ai_agent.enabled = false`; requires `AIServices` + Standard BYO setup + `Microsoft.App/environments` subnet **at creation** + post-`2026-06-25` project for private ACR |
| **SDK maturity (Python)** | **100% GA** (`agent-framework-core` + `agent-framework-openai`) | Foundry Hosted Agents service is GA; Python MAF Foundry hosting adapter remains **prerelease** |

## 3. Architectural Recommendation

Do **not** treat ACA as a temporary hack, and do **not** treat Foundry Hosted Agents as a mandatory replacement for every component:
- **Use ACA + MAF** for the controlled production path **today** and for high-concurrency, stateless **Zone 1 Front Door routing**.
- **Use Foundry Hosted Agents + MAF** (once `WP-01A` clears ALZ/Hub prerequisites and the Python hosting package reaches GA) for **long-running, stateful specialist agents** needing persistent session files, VM isolation, dedicated Entra Agent Identities, and Foundry-managed agent endpoints.
