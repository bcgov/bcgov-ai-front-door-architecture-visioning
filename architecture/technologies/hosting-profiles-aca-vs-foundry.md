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
| **HTTP/protocol host** | `hosts/fastapi_host.py` (+ opt-in `a2a_host.py`) | `hosts/foundry_server.py` (`Responses`, `Invocations`; also `Invocations (WebSocket)` and native `Activity`). **A2A v1.0 is a platform endpoint that requires the Responses protocol** (see §2.1) |
| **Scaling & billing** | Dedicated Workload Profile / KEDA replicas (cost-predictable for high-concurrency stateless Zone 1 routing) | Billed per session on **allocated** (not used) vCPU/RAM, *including idle time before suspension*; idle timeout 2–240 min (default 15). One version serves 100% of traffic (no traffic splitting) |
| **Session state & files** | Application-managed (or stateless) | Built-in VM-isolated `$HOME`/`/files` persistence across turns; sessions deleted after 30 days idle; separate durable **state store** (default 30-day idle expiry) can hold MAF checkpoints |
| **Agent identity** | Managed Identity / custom Entra wiring | Auto-provisioned per-agent **Entra Agent Identity** (distinct from project MI) |
| **BC Gov ALZ readiness (Nov 2026)** | **Proven live** in TEST ALZ behind private ILB & private Hub APIM | Blocked by `Deny deployment of selected Azure AI Services` + Hub `ai_agent.enabled = false`; requires `AIServices` + Standard BYO setup + `Microsoft.App/environments` subnet **at creation** + post-`2026-06-25` project for private ACR |
| **SDK maturity (Python)** | **100% GA** (`agent-framework-core` + `agent-framework-openai`) | Foundry Hosted Agents service is GA; Python MAF Foundry hosting adapter remains **prerelease** |

### 2.1 Hosted-Agent A2A Constraints (Microsoft Learn, verified 2026-11-22)

A2A v1.0 is GA on Foundry hosted agents, but narrower than our opt-in `a2a_host.py`:

- Only **v1.0** over **JSON-RPC**. Callers must send `A2A-Version: 1.0` (header) or `a2a-version=1.0` (query); otherwise the request is treated as v0.3.
- Each call must be a single-turn `SendMessage`: no `contextId`, no `taskId`, no `configuration.returnImmediately=true`. `GetTask` is unsupported. Violations return `HOSTED_AGENT_NOT_SUPPORTED`.
- Text modality only; no streaming (SSE); the agent must use the Responses protocol; callers need the **Foundry Agent Consumer** role or higher.
- Implication: multi-turn state and long-running tasks over A2A stay in our ACA host; Foundry A2A suits stateless specialist delegation.

Sources: [Hosted agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents), [Enable incoming A2A](https://learn.microsoft.com/azure/foundry/agents/how-to/enable-agent-to-agent-endpoint#limitations), [MAF Foundry hosting](https://learn.microsoft.com/agent-framework/hosting/foundry-hosted-agent).

### 2.2 What `small-claims-agent-app` Has Actually Exercised

Evidence from the tested app (`JAG-CSO-Assistant/apps/small-claims-agent-app`, private for now), read against the code on 2026-11-22:

| Seam | Evidence level | Detail |
|---|---|---|
| ACA FastAPI host | **Observed execution** | Deployed to TEST ALZ; `POST /api/chat` deterministic reply in `0.144s` (0 LLM calls); locked `agent-framework-core==1.26.0` + `agent-framework-openai==1.18.2` (GA-only `requirements.txt`) |
| A2A host (`hosts/a2a_host.py`) | **Configured integration**, gated by `A2A_ENABLED` | Serves `/.well-known/agent-card.json` and `POST /a2a`, handling JSON-RPC **`message/send`**; live check showed it disabled (`404`) by design. Not exercised against a peer |
| Foundry host (`hosts/foundry_server.py`) | **Configured integration**, not deployed | Source states it is optional and not used by the ACA deployment; wraps `azure-ai-agentserver-agentframework` (`requirements-foundry.in`, commented pre-release pin) |

Gaps against Microsoft Learn (§2.1) to close before any Foundry specialist is claimed portable:

1. **A2A method and version:** Foundry hosted A2A expects v1.0 `SendMessage` with `A2A-Version: 1.0`; our host handles `message/send`. Align the host and agent card before delegating between the two.
2. **Hosting package:** Learn's current MAF path is `agent-framework-foundry-hosting` (`ResponsesHostServer` / `InvocationsHostServer`, prerelease). Our adapter targets `azure-ai-agentserver-agentframework`; re-evaluate which to keep.
3. **A2A on Foundry requires Responses:** our Hub client is `/chat/completions`; the Responses client stays a stub until the Hub PII policy is fixed (`WP-01A`).

## 3. Architectural Recommendation

Do **not** treat ACA as a temporary hack, and do **not** treat Foundry Hosted Agents as a mandatory replacement for every component:
- **Use ACA + MAF** for the controlled production path **today** and for high-concurrency, stateless **Zone 1 Front Door routing**.
- **Use Foundry Hosted Agents + MAF** (once `WP-01A` clears ALZ/Hub prerequisites and the Python hosting package reaches GA) for **long-running, stateful specialist agents** needing persistent session files, VM isolation, dedicated Entra Agent Identities, and Foundry-managed agent endpoints.
