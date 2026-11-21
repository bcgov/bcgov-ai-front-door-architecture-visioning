# Technology Profile: Microsoft Agent Framework (MAF 1.0)

> **Role:** Unified application and workflow orchestration fabric — **how we build** government agents so deterministic software and probabilistic AI participate in the same workflow without forcing every turn through an LLM.
>
> **Deep-Dive Evidence:** [research/microsoft-agent-framework-maf.md](../../research/microsoft-agent-framework-maf.md) • **Reference Implementation:** `WP-01B` (`small-claims-agent-app` V2)

## 1. Plain-Language Mental Model

MAF is **not** synonymous with "LLM." It is Microsoft's GA (April 2026) successor to Semantic Kernel and AutoGen that lets a team build an agentic application out of composable software building blocks:

| MAF Building Block | What It Does in BC.Gov Front Door |
|---|---|
| **`WorkflowBuilder` / `Workflow`** | Directed graph controlling what runs and in what order (`TurnGateExecutor → StepValidatorExecutor → ClarifyAgentExecutor`). |
| **`Executor`** | Ordinary, deterministic Python/.NET code inside the workflow (schema validation, regexes, statutory thresholds, reviewed FAQs — **0 LLM calls**). |
| **`Agent` / `AgentExecutor`** | The reasoning node invoked *only* when genuine ambiguity or conversational synthesis is required. |
| **`SkillsProvider` (`ContextProvider`)** | Native progressive-disclosure loader reading versioned `SKILL.md`, `assets/step-rules.json`, and `references/` (local `FileSkillsSource` today; Key Vault Signed-Blob provider in `WP-03`). |
| **Chat / Model Client** | Swappable model transport (`OpenAIChatCompletionClient` targeting Hub `/chat/completions` today; `OpenAIChatClient` for `/responses` or Decision 1.1 client later). |
| **Middleware** | Cross-cutting OpenTelemetry (`enable_sensitive_data=False`, zero PII/body logging), HTTP 429 exponential backoff, and graceful fallback. |
| **Host Adapter (`hosts/`)** | Thin outer entrypoint exposing the exact same `core/` capability on ACA FastAPI, A2A v1.0 (`/a2a`), or Foundry Hosted Agents (`PORT=8088`). |

## 2. Standard 3-Layer Portability Seam

```text
core/       # Zero FastAPI, ACA, or Foundry imports (workflow.py, validators.py, turn_gate.py, agent.py, skills.py, middleware.py)
clients/    # Swappable Hub /chat/completions, /responses, and Decision 1.1 clients
hosts/      # fastapi_host.py (ACA), a2a_host.py (A2A v1.0), foundry_server.py (Foundry Hosted Agents PORT=8088)
```

## 3. Verified Python 3.12 GA Packaging (Nov 2026)

- **Core GA packages:** `agent-framework-core==1.26.0` + `agent-framework-openai==1.18.2` (superseding pre-GA `agent-framework-azure-ai`, which stopped at `1.0.0rc6`; `agent-framework-foundry==1.16.2` is also GA).
- **Hub `/chat/completions` compatibility:** Use `OpenAIChatCompletionClient` with `api-key` / `Ocp-Apim-Subscription-Key` headers and split `?api-version=...` into `default_query` before stripping `/chat/completions`.
- **Pre-release adapters isolated:** Keep `agent-framework-a2a` and Foundry hosting adapters (`azure-ai-agentserver-agentframework` / `agent-framework-foundry-hosting`) in `requirements-foundry.in` so the core ACA `requirements.txt` remains 100% GA.
