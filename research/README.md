# Research notes

- [BC Gov Azure Landing Zone & AI Services Hub Experiment (Nov 2026)](alz-ai-hub-experiment-2026-11.md) — applied empirical findings (ALZ policy blockers, AI Hub gateway/PII redaction limits, private APIM route, and Container Apps Plan B validation)
- [Microsoft Agent Framework (MAF) Deep Dive (Nov 2026)](microsoft-agent-framework-maf.md) — MAF 1.0 GA portability across ACA Plan B and Foundry Hosted Agents, native `SKILL.md` / A2A v1.0 / MCP Streamable HTTP, deterministic `WorkflowBuilder` graphs, and OTel PII safety
- [Microsoft Foundry Hosted Agents Deep Dive (Nov 2026)](foundry-hosted-agents-deep-dive.md) — per-session VM sandboxes, protocols (Responses/Invocations/A2A), VNet injection & post-2026-06-25 private ACR prerequisites, Entra Agent ID, and billing/scaling comparison vs. ACA Plan B
- [Microsoft Decision 1.1 Routing & Hybrid Gating Research (Nov 2026)](microsoft-decision-1-1-routing.md) — Ignite Nov 2026 GA `/providers/microsoft/v1/systemone` batched scoring (~123 ms, $0 output tokens), hybrid specialist gating (deterministic/tool/LLM/human), Front Door federated routing, and Hub APIM/FOIPPA blockers
- [Microsoft & Azure Federated Agent Architecture Research (Nov 2026)](external/bc_gov_ai_front_door_architecture_research.md)
- [GPT-6 Astra Architecture Gap & Provincial Scale Review](external/astra6-architecture-gap-review.md)
- [Claude Opus 5.5 High-Effort Architecture Review](external/opus55-architecture-review.md)
- [Multi-Persona Architecture Review Synthesis (Security, Red Team, Compliance, Performance)](external/persona-reviews-summary.md)
- [Microsoft implementation hypothesis](microsoft-platform.md)
- [MCP, agent-to-agent, and capability contracts](mcp-a2a-registry.md)
- [Privacy, security, quality, and human service](assurance.md)
- [Shared document-processing (IDP) platform lessons](document-processing-platform-lessons.md) — reusable forms/OCR platform as a discoverable, asynchronous, human-in-the-loop capability; Front Door discovers and hands off rather than rebuilding
- [`ai-adoption-document-intelligence` lessons](external/ai-adoption-document-intelligence-lessons.md) — summary of the shared platform's source: workflow-as-data, human gate, benchmarking, metering, retention and engine evidence
- [nr-ai-form lessons](external/nr-ai-form-lessons.md) and [three-repo cross-review](nr-ai-form-review.md) — evidence-based comparison of another ministry's implementation, our POCs and this architecture
- [Source links](sources.md)

These are research notes, not approved standards. Product details change; validate them against current official documentation before a design decision.
