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

## 4. Official Capability Map (Microsoft Learn Overview, Nov 2026)

Microsoft groups MAF into four areas: **Agents**, **Harness Agent**, **Workflows**, and **Integrations**. Full evidence and sources: [research §7](../../research/microsoft-agent-framework-maf.md#7-official-overview-cross-check-microsoft-learn-updated-2026-10-28).

| Official area | Front Door use | Status to respect |
|---|---|---|
| Agents | Leaf domain agents and the reasoning node in the router | GA (Python, .NET) |
| Harness Agent | Reference for planning/todo patterns in `WP-02`; not the production orchestrator | Python `create_harness_agent` GA; background agents, file access, looping experimental |
| Workflows (graph) | Deterministic router with typed edges, `<= 2` hop cap, HITL | GA across SDKs |
| Workflows (functional `@workflow`) | Not used in `WP-02` | Python experimental |
| Integrations | Model clients, MCP, A2A, context providers, middleware | Varies per package; pin pre-release adapters separately |

### 4.1 Decision Rule (Official, Aligned With Front Door Principles)
1. If a plain function can do the step (validation, regex, threshold, statutory rule), write a **function executor**. No agent.
2. If the process has fixed steps, use a **workflow graph** with deterministic executors.
3. Use an **agent** only for open-ended reasoning, ambiguity, or conversational synthesis, and always inside a workflow with a hop cap.

### 4.2 Harness Defaults That Conflict With Invariants
The Harness turns on several capabilities by default. Each one must be explicitly reviewed or disabled before any Zone 1 or Zone 2 use:

| Default | Conflict | Required action |
|---|---|---|
| File memory (session-scoped) | Persists user content outside the approved store | Disable for Zone 1; review for Zone 2 |
| Web search (where supported) | Sends queries outside the APIM `/mcp` tool boundary | Disable explicitly |
| Standing and auto-approval rules | Can bypass human confirmation for consequential actions | Use explicit allowlists; never on `WP-05` actions |
| Compaction (when token limits set) | Summaries may retain personal data | Add to the PII review checklist |
| Shell execution (opt-in) | Not allowed for citizen-facing agents | Keep off |

### 4.3 Packaging and Setup Notes
- The official quickstart uses `FoundryChatClient` and a Foundry project endpoint. The BC Gov Hub currently returns `404` for `/api/projects`, so **use `OpenAIChatCompletionClient` against the Hub `/chat/completions` path** as in §3.
- `.env` files are **not** loaded automatically. Inject ACA secrets from Key Vault as environment variables, and call `load_dotenv()` only in local development.
- Go is public preview. Declarative agents, CodeAct, and functional workflows are not implemented there. Use Python or .NET for `WP-02`.

### 4.4 Third-Party Systems
Microsoft states that third-party servers, agents, code, and non-Azure direct models are used at the deploying team's own risk, and the team is responsible for data flows and residency. Any MCP server, A2A specialist, or model endpoint outside the BC Gov boundary is a third-party system and must be classified in the `WP-03` data-flow review.
