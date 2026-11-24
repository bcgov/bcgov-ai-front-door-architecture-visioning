# Technology Profile: Azure Monitor / App Insights with OpenTelemetry

> **Catalog:** `TECH-019` (`target`, Zones 1–3) • **Role:** PII-safe tracing, metrics and FinOps across MAF workflows, MCP/A2A hops and hosts.
>
> **Used by:** [ACA Plan B deployment](../patterns/aca-maf-plan-b-deployment.md) (`Obs` node), [MAF specialist workflow sequence](../patterns/maf-specialist-workflow-sequence.md) • **ADR / WP:** `ADR-011`, `WP-01B`, `WP-02`–`WP-04`

## 1. Plain-Language Mental Model

MAF emits OpenTelemetry (GenAI semantic conventions) for agents, and extra spans for workflow executors and edges. We export to Application Insights through a private endpoint. The rule is **metadata only**: which step ran, how long, which route, never what the citizen typed.

## 2. How It Works in MAF (Microsoft Learn, verified 2026-11-22)

| Item | Behaviour | Our setting |
|---|---|---|
| Setup | `configure_otel_providers()` reads standard `OTEL_*` variables; or app-owned OTel plus `enable_instrumentation()` | Call once at startup in the host, never in `core/` |
| Sensitive data | Prompts, responses, tool arguments and results are captured only when `ENABLE_SENSITIVE_DATA=true` (default `false`) | Keep `false`; pass `enable_sensitive_data=False` explicitly |
| Workflow spans | Executor and edge spans include `edge_group.delivery_status` (`delivered`, `dropped condition false`, `buffered`, ...) | Use to prove deterministic gates ran before any model call |
| Errors with sensitive data off | Failures keep `ERROR` status and error type but omit exception messages and tracebacks | Matches the zero-PII posture |
| Duplicate logs | `configure_otel_providers()` attaches to the `agent_framework` logger | Prefer app-owned setup if the root logger is already exported |
| Hosted agents | Foundry injects an App Insights connection string; protocol libraries emit traces by default | Use the injected value; no secret in env vars |

## 3. Front Door Rules

1. **No prompt, message-body or citizen-PII logging** in any signal (host, gateway, middleware).
2. **Trace continuity:** W3C `traceparent` across A2A and MCP (`_meta`); span links for Service Bus async hops (Zone 2+).
3. **Counters for the architecture, not just ops:** LLM calls per turn (target `0` for routine turns, `<= 2` hop cap), gate route taken, fallback activations (`ai: False`), 429 retries.
4. **FinOps:** per-session allocated vCPU/RAM on Foundry hosting, Hub token usage and idle-time billing.
5. **Residency:** workspace in Canada Central; private ingestion only.
6. **Agent identity:** set a stable `gen_ai.agent.id` per agent rather than a per-start random value.

## 4. Open Items

Private Link scope for Azure Monitor in the ALZ; log retention vs. records policy; whether Hub tenant usage telemetry is reachable from the spoke.

## 5. Sources

[Agent Framework observability](https://learn.microsoft.com/agent-framework/agents/observability) • [Workflow observability](https://learn.microsoft.com/agent-framework/workflows/observability) • [Hosted agents: Observability](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)

## 6. Privacy acceptance clarification (2026-11-24)

`enable_sensitive_data=False` is required but does not prove all app/SDK/gateway exporters are body-free. Apply the [data-view allowlist](../data-architecture.md#8-lifecycle-audit-and-finops) and test synthetic sensitive canaries in success/error paths. Exclude raw citizen `sub`, filenames, exception text and URL query strings. Agent 365 export is a separate, disabled-by-default integration pending field/residency approval; an Azure Monitor workspace's region does not control its geography.
