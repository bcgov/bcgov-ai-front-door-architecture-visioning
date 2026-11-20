# Microsoft implementation hypothesis

## Product-role map

### Microsoft Agent 365

Use as an enterprise agent inventory, governance, lifecycle, and control-plane capability. Validate supported agent types, synchronization APIs, policy scope, licensing, and current availability. Do not assume its administrative registry supplies the semantic routing contract required by the public front door.

### Microsoft Entra Agent ID

Use for agent/workload identity, access policy, governance, and traceable agent-to-agent or agent-to-tool calls where supported. Validate behavior for each runtime and public-to-domain delegation pattern.

### Microsoft Foundry Agent Service

Candidate pro-code runtime for the BC.Gov Front Door and sophisticated domain agents. Validate public-channel architecture, networking, data residency, model choices, evaluation, safety, telemetry, and operational controls.

### Microsoft Copilot Studio

Candidate low-code runtime for business-owned/domain capabilities when its channel, identity, connector, governance, and public deployment features meet the service requirements.

### Microsoft Defender and Purview

Candidate cross-cutting security operations and information-governance components. Map exact features and licensing to threat, data, records, audit, and incident-response requirements.

## Recommended separation

- **Runtime path:** channel controls → front-door runtime → deterministic filters + semantic registry → domain capability → governed tools/services.
- **Control plane:** inventory, identity, approval, lifecycle, policy, monitoring, audit, privacy, and records controls across the estate.
- **Synchronization:** stable capability ID links runtime manifests to enterprise inventory and ownership information.

## Validation spikes

1. Register one Foundry agent and one Copilot Studio agent; map their enterprise inventory identifiers to BC.Gov capability manifests.
2. Route a public request using deterministic audience/classification filters before semantic ranking.
3. Delegate through a typed handoff without sharing the full transcript.
4. Invoke one governed MCP/API tool using least privilege and end-to-end correlation.
5. Suspend a capability in the control plane and prove it becomes ineligible in runtime discovery.
6. Trace a response to model, instruction, reference, tool, and policy versions.

## Current official starting points

- Agent registry: https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview
- Agent governance/lifecycle actions: https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-actions
- Foundry Agent Service: https://learn.microsoft.com/en-us/azure/foundry/agents/overview
- Entra Agent ID: https://learn.microsoft.com/en-us/entra/agent-id/
- Copilot Studio publish/deploy concepts: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels
