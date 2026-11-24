# Technology Profile: Azure API Management as the Spoke AI Gateway

> **Catalog:** `TECH-006` (`spike_verify`, Zone 1) • **Role:** the Front Door's own **spoke-deployed** gateway for MCP (`/mcp`), A2A and API traffic. It is separate from the shared Hub APIM described in [BC Gov AI Services Hub](bc-gov-ai-services-hub.md).
>
> **Used by:** [ACA Plan B deployment](../patterns/aca-maf-plan-b-deployment.md) (`FD_Client -. MCP Streamable HTTP .-> SpokeAPIM`), [MAF specialist workflow sequence](../patterns/maf-specialist-workflow-sequence.md) • **Work packages:** `WP-01`, `WP-01A`, `WP-02`–`WP-04`

## 1. Plain-Language Mental Model

Agents never call tools or peers directly. They go through one governed choke point that authenticates, rate-limits, logs and (carefully) rewrites traffic. APIM is that choke point for **tools (MCP)**, **agent-to-agent (A2A v1.0)** and **REST backends**.

## 2. What APIM Provides (Microsoft Learn, verified 2026-11-22)

| Need | APIM capability |
|---|---|
| Tools for agents | Expose a REST API as an MCP server, or front an existing MCP server; Streamable HTTP at `/mcp` (SSE `/sse` + `/messages` is the deprecated transport) |
| Agent delegation | Import and manage **A2A agent APIs** |
| Model traffic | OpenAI Chat Completions / Responses schemas, token limits, observability policies |
| Governance | Central authentication, authorization and monitoring for MCP servers; Microsoft Agent 365 integration (preview) can inventory and block servers and tools |

**Naming caution:** Learn now distinguishes the new **AI Gateway** product (`Microsoft.ApiManagement/aigateways`, primary path for latest AI features) from the **API Management service**. They are complementary; existing AI workloads on APIM keep working. Re-check which one `TECH-006` should target before provisioning, and confirm tier availability inside the ALZ.

## 3. Front Door Rules

- **Zone-scoped:** one spoke gateway per zone; Zone 1 only today.
- **Protocol-preserving policies:** any policy must keep Responses, A2A v1.0 and MCP `/mcp` intact. The Hub's `pii-anonymization.xml` shows the failure mode: rewriting only `messages` breaks `/responses`. Avoid body rewrites that assume chat-completion shape.
- **Body logging off:** `payloadBytes=0`; no prompt or citizen text in gateway logs.
- **Revocation latency:** `<= 15 s` CRL target for revoking a tool or skill.
- **Trace propagation:** forward W3C `traceparent` (and MCP `_meta`); see [Observability](azure-monitor-opentelemetry-observability.md).
- **Foundry-hosted A2A:** if a specialist runs as a Foundry hosted agent, the gateway must send `A2A-Version: 1.0` and single-turn text-only `SendMessage` calls ([hosting profiles §2.1](hosting-profiles-aca-vs-foundry.md)).
- **Foundry MCP routing:** Foundry no longer auto-registers MCP servers with a gateway. Configure the route in the gateway first, then enter the gateway endpoint in the tool.

## 4. Open Items

Tier and region availability in the ALZ; Private Endpoint and DNS integration for the spoke instance; final choice between APIM service and AI Gateway (`ADR-005`, `ADR-011`, `ADR-013`).

## 5. Sources

[AI gateway in API Management](https://learn.microsoft.com/azure/api-management/genai-gateway-capabilities) • [About MCP servers in API Management](https://learn.microsoft.com/azure/api-management/mcp-server-overview) • [AI Gateway vs API Management service](https://learn.microsoft.com/azure/ai-gateway/compare-api-management-service) • [Govern MCP tools by using a gateway](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/governance)

## 6. Enforcement ownership clarification (2026-11-24)

The [contracts profile](../contracts-v0.md#8-mcp-authorization-and-approval-profile) separates APIM token/admission policies from backend resource authorization, global budgets, durable approval and idempotency. Validate the chosen APIM SKU's MCP and private-network support rather than assuming feature parity with the separate AI Gateway product. `payloadBytes=0` controls diagnostic body capture; streaming behavior and response buffering require separate tests. A 15-second revocation refresh is our implementation target, not a built-in APIM guarantee. Do not blindly forward citizen tokens to a different audience. [Microsoft MCP authorization](https://learn.microsoft.com/en-us/azure/api-management/secure-mcp-servers).
