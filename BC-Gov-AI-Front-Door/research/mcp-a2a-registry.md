# MCP, agent-to-agent delegation, and capability discovery

## Keep the concerns distinct

- **Capability discovery:** decides who or what is eligible and suitable for a citizen goal.
- **Agent-to-agent delegation:** transfers a typed, minimized work request between governed capabilities.
- **MCP:** exposes tools, resources, and prompts to an AI application through a standardized protocol.
- **API/workflow execution:** performs deterministic government actions.

MCP should not be treated as a universal substitute for service catalogues, authorization, agent-to-agent contracts, or business-process APIs.

## Proposed runtime sequence

`discover domain → load domain instructions → discover specialist → typed handoff → load skill/references → expose approved MCP/API tools → execute → validate`

## Design requirements

- Versioned manifests and handoff schemas.
- Deterministic policy filtering before semantic ranking.
- Explicit tool allowlists and least-privilege credentials.
- Provenance for registry result, instructions, sources, and tool evidence.
- Timeouts, idempotency, confirmation, compensation, and safe retries for actions.
- Protection against prompt injection, tool poisoning/confusion, impersonation, and confused-deputy behavior.
- Human interruption/abandonment and resumable work.
- Independent conformance and adversarial tests.

## Official starting point

- MCP specification: https://modelcontextprotocol.io/specification/2026-07-28
- Draft/latest work should be reviewed separately before adoption: https://modelcontextprotocol.io/specification/draft
