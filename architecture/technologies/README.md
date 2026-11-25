# Core AI Technology Profiles (`architecture/technologies/`)

Concise, durable architectural profiles for the core AI application, decision, and hosting technologies used in the BC Government AI Front Door. Detailed empirical evidence, benchmarks, and external citations live in [research/](../../research/README.md).

## Mental Model in Five Sentences

1. **Microsoft Agent Framework (MAF 1.0)** is **how you build** the intelligent application (deterministic executors + decision gates + generative agents + skills).
2. **Azure Container Apps (ACA)** is **where you run** that MAF application today inside the BC Gov Azure Landing Zone with full network/ingress control and predictable stateless scaling.
3. **Microsoft Foundry Hosted Agents** is an **Agent-PaaS place to run the exact same MAF application** when you want Microsoft to operate per-session VM sandboxes, persistent files/state, dedicated Entra Agent Identities, and managed agent endpoints.
4. **Microsoft Decision 1.1** is **MAF's fast probabilistic switchboard and output grader** (ranking already-authorized choices before generation, and evaluating after generation what it produced—without generating prose).
5. **Foundry IQ (formerly Azure AI Search)** is the indexed-search and knowledge-retrieval layer; direct Search APIs remain available alongside optional knowledge-base and agentic-retrieval APIs.

| Profile | Role in Architecture | Deep-Dive Research |
|---|---|---|
| [Foundry IQ (Azure AI Search)](foundry-iq-azure-ai-search.md) (`TECH-007`, `TECH-017`) | Capability registry, authoritative content indexes, and optional managed agentic retrieval | [Azure AI Search / Foundry IQ docs](https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search) |
| [Microsoft Agent Framework (MAF 1.0)](microsoft-agent-framework.md) | Application & workflow orchestration fabric (`core/`, `clients/`, `hosts/`) | [microsoft-agent-framework-maf.md](../../research/microsoft-agent-framework-maf.md) |
| [Hosting Profiles: ACA vs. Foundry Hosted Agents](hosting-profiles-aca-vs-foundry.md) | Two deployment profiles for the same portable MAF capability | [foundry-hosted-agents-deep-dive.md](../../research/foundry-hosted-agents-deep-dive.md) • [alz-ai-hub-experiment-2026-11.md](../../research/alz-ai-hub-experiment-2026-11.md) |
| [Microsoft Decision 1.1 (System One)](microsoft-decision-1-1.md) | Pre-generation routing/gating & post-generation evaluation model | [microsoft-decision-1-1-routing.md](../../research/microsoft-decision-1-1-routing.md) |
| [BC Gov AI Services Hub](bc-gov-ai-services-hub.md) (`TECH-023`) | Shared model gateway: what works (`/chat/completions`) vs. blocked (`/responses`, Agent Service, Decision 1.1) | [alz-ai-hub-experiment-2026-11.md](../../research/alz-ai-hub-experiment-2026-11.md) |
| [Azure API Management AI Gateway](azure-api-management-ai-gateway.md) (`TECH-006`) | Spoke gateway for MCP `/mcp`, A2A v1.0 and API traffic | [mcp-a2a-registry.md](../../research/mcp-a2a-registry.md) |
| [Azure Monitor / OpenTelemetry](azure-monitor-opentelemetry-observability.md) (`TECH-019`) | PII-safe traces, metrics and FinOps | [microsoft-agent-framework-maf.md](../../research/microsoft-agent-framework-maf.md) |
| [Private ACR and Container Supply Chain](private-acr-container-supply-chain.md) (`TECH-018`) | Private registry, OIDC push, scan gates, hosted-agent image rules | [foundry-hosted-agents-deep-dive.md](../../research/foundry-hosted-agents-deep-dive.md) |
