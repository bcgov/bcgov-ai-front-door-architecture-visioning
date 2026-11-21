# Core AI Technology Profiles (`architecture/technologies/`)

Concise, durable architectural profiles for the core AI application, decision, and hosting technologies used in the BC Government AI Front Door. Detailed empirical evidence, benchmarks, and external citations live in [research/](../../research/README.md).

## Mental Model in Four Sentences

1. **Microsoft Agent Framework (MAF 1.0)** is **how you build** the intelligent application (deterministic executors + decision gates + generative agents + skills).
2. **Azure Container Apps (ACA)** is **where you run** that MAF application today inside the BC Gov Azure Landing Zone with full network/ingress control and predictable stateless scaling.
3. **Microsoft Foundry Hosted Agents** is an **Agent-PaaS place to run the exact same MAF application** when you want Microsoft to operate per-session VM sandboxes, persistent files/state, dedicated Entra Agent Identities, and managed agent endpoints.
4. **Microsoft Decision 1.1** is **MAF's fast probabilistic switchboard and output grader** (deciding before generation what the agent may do, and evaluating after generation what it produced—without generating prose).

| Profile | Role in Architecture | Deep-Dive Research |
|---|---|---|
| [Microsoft Agent Framework (MAF 1.0)](microsoft-agent-framework.md) | Application & workflow orchestration fabric (`core/`, `clients/`, `hosts/`) | [microsoft-agent-framework-maf.md](../../research/microsoft-agent-framework-maf.md) |
| [Hosting Profiles: ACA vs. Foundry Hosted Agents](hosting-profiles-aca-vs-foundry.md) | Two deployment profiles for the same portable MAF capability | [foundry-hosted-agents-deep-dive.md](../../research/foundry-hosted-agents-deep-dive.md) • [alz-ai-hub-experiment-2026-11.md](../../research/alz-ai-hub-experiment-2026-11.md) |
| [Microsoft Decision 1.1 (System One)](microsoft-decision-1-1.md) | Pre-generation routing/gating & post-generation evaluation model | [microsoft-decision-1-1-routing.md](../../research/microsoft-decision-1-1-routing.md) |
