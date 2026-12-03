# Deep-Dive Technical Research: Microsoft Agent Framework (MAF)

> **Status:** Deep-dive technical evaluation for `WP-01A` and `WP-02` (November 2026).
>
> **Scope:** Evaluates **Microsoft Agent Framework (MAF)** maturity, hosting portability between **Azure Container Apps (ACA Plan B)** and **Microsoft Foundry Hosted Agents**, native **A2A v1.0** and **MCP (Streamable HTTP)** support, deterministic graph workflows, observability/security, and fit against empirical **BC Gov Azure Landing Zone (ALZ) & AI Services Hub** constraints ([alz-ai-hub-experiment-2026-11.md](alz-ai-hub-experiment-2026-11.md)).

---

## Executive Verdict

**Recommendation: Evaluate Microsoft Agent Framework (MAF) for the ACA Plan B `WP-02` spike using the execution boundaries and tests below; treat Foundry portability and production adoption as decisions requiring separate evidence.**

MAF reached **v1.0 General Availability (GA) on April 2, 2026** for both **Python** and **.NET**. Its architecture offers mechanisms relevant to the strategic tension uncovered in the November 2026 ALZ experiment; deployment and portability claims require separate verification:

1. **Portability seam:** A shared MAF agent can be composed behind separate hosting and model-client adapters. Small Claims uses `OpenAIChatCompletionClient` with `AsyncOpenAI` against the Hub chat-completions endpoint. A zero-rewrite Foundry promotion has not been demonstrated; validate workflow hosting, identity, networking, and feature compatibility in the target environment.
2. **Framework mechanisms:** MAF offers workflow, middleware, context, tool, and observability primitives. Domain rules, authorization, PII-safe configuration, retries, and governance remain application and platform responsibilities. Python runtime skills in the pinned Small Claims implementation use `SkillsProvider(FileSkillsSource(...))`; other protocol and hosting integrations require independent validation.
3. **Unblocks `WP-02` today:** Because MAF's chat-completions client targets standard `/chat/completions`, it works cleanly through the current BC Gov AI Services Hub private APIM gateway despite the Hub's `pii-anonymization.xml` policy currently breaking `/openai/v1/responses`.

> **Empirical Python 3.12 Verification (`WP-01B`, Nov 2026 — `JAG-CSO-Assistant` `feat/small-claims-v2-maf`):** Live `pip-compile` + `pytest` (`20/20` passed, zero conflicts with `fastapi==0.165.0` / `opentelemetry-api==1.45.2`) confirmed four concrete 1.0 GA packaging details:
> 1. `agent-framework-azure-ai` stopped at `1.0.0rc6`; superseded at 1.0 GA by **`agent-framework-core==1.26.0`**, **`agent-framework-openai==1.18.2`**, and **`agent-framework-foundry==1.16.2`**. Use **`OpenAIChatCompletionClient`** (in `agent-framework-openai`) with `base_url` + custom APIM headers (`api-key`, `Ocp-Apim-Subscription-Key`) for Hub `/chat/completions`; `OpenAIChatClient` targets `/responses`.
> 2. Pre-GA `FileAgentSkillsProvider` evolved at 1.0 GA into **`SkillsProvider(FileSkillsSource(...))`** exported directly from `agent_framework` (`ContextProvider`).
> 3. `Agent(middleware=[...])` executes `AgentMiddleware` for all `SupportsChatGetResponse` clients (including mock `BaseChatClient` stubs), whereas `ChatMiddleware` runs on clients inheriting `ChatMiddlewareLayer` (e.g., `OpenAIChatCompletionClient`).
> 4. `agent-framework-a2a` (`1.0.0b261112`) and `azure-ai-agentserver-agentframework` (`1.0.0b17`) remain **pre-release**; isolating them in `requirements-foundry.in` keeps core ACA `requirements.txt` 100% GA.

---

## Implementation evidence update: Small Claims V2 (November 2026)

This update draws on the sibling JAG-CSO-Assistant application’s `small-claims-agent-app/docs/maf-implementation-guide.md` and `maf-implementation-flow.mmd`, and its mocked-model tests. It qualifies older design and portability claims throughout this research: treat proposed features as targets until exercised in Front Door and its actual infrastructure.

### Four MAF capability areas: Small Claims implementation map

This map describes the Small Claims source and test paths, not a claim that every
feature is live in Front Door or that a particular deployment revision is healthy.
The overall citizen-facing Small Claims application is the assistant; MAF `Agent`
is one framework object inside it. **Executed by MAF does not mean provided by MAF.**

| Microsoft capability area | Small Claims status | What is actually wired and who supplies behaviour |
|---|---|---|
| **Agents** | **USED** | The application constructs MAF `Agent`. Its `ClarifyAgentExecutor` calls `Agent.run()` when application-owned deterministic routing forwards a turn. MAF `OpenAIChatCompletionClient` connects the agent pipeline to the app-configured OpenAI `AsyncOpenAI` Hub/APIM connection. |
| **Harness Agent** | **NOT USED** | The app does not construct a MAF Harness Agent or use its planning, todos, compaction, harness file/memory facilities, background agents, or autonomous long-running loops. |
| **Workflows** | **USED** | MAF `WorkflowBuilder`, `Workflow`, `Executor`, `handler`, and `WorkflowContext` execute `TurnGateExecutor -> StepValidatorExecutor -> ClarifyAgentExecutor`. The app supplies the turn gate, JSON rules engine, validations, deterministic replies and decision to seek clarification. |
| **Integrations** | **USED** | The app wires the model client, native Agent Skills provider, skill-tool invocation, agent/chat middleware and OpenTelemetry configuration described below. The provider and tool loop are framework mechanisms; skill content, runner controls, retries, fallback and logging policy are application code. |

The configured host is FastAPI/Uvicorn in Azure Container Apps, with MAF used as
Python libraries. `hosts/foundry_server.py` is an optional Foundry Hosted Agent
entrypoint; it is not the current ACA host or proof of a Foundry deployment. The
normal Small Claims chat path does not use MCP servers/tools, MAF multi-agent
orchestration, or an app-managed MAF session/history passed across turns. Tests
create sessions for isolated tool/approval scenarios; that is not evidence of
persistent production chat history. The A2A agent-card capability listing is not
MAF Agent Skills or proof of a MAF A2A executor.

The app configures MAF `configure_otel_providers(enable_sensitive_data=False)`;
framework instrumentation is distinct from the app's metadata-only logging and
retry policies. Actual export depends on runtime configuration. Native MAF Agent,
Chat, and applicable Function middleware are mechanisms; the app has custom Agent
and Chat middleware but no custom `FunctionMiddleware` subclass.

### Ownership and execution

| MAF mechanism | Small Claims application responsibility |
|---|---|
| `Agent`, `WorkflowBuilder`, `Executor`, `handler`, `WorkflowContext` | Factory, graph wiring, deterministic turn gate, JSON rules, postal-code validation, FAQs and routing decisions |
| `OpenAIChatCompletionClient` and function-invocation pipeline | Hub URL parsing, API-version query, authentication headers, deployment selection and application error mapping |
| `FileSkillsSource`, `SkillsProvider`, `ContextProvider` | Packaged skill content and application-owned `SmallClaimsSkillSource` / `LocalSmallClaimsSkillSource` adapter |
| Agent/chat/function middleware hooks and invocation contexts | Application retry, telemetry and tool-execution policies; host-owned fallback |
| Skill discovery, native tool operations and script-approval mechanism | Script implementation, allowlist, host workspace, execution policy and approval/resume integration |

`AsyncOpenAI` is the OpenAI SDK's asynchronous HTTP transport, not a MAF class. The application configures it with the Hub base URL, `default_query`, and API Management (APIM) headers, then passes it into `OpenAIChatCompletionClient`. Microsoft’s [Python pipeline documentation](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/agent-pipeline?pivots=programming-language-python) distinguishes the outer Agent pipeline from the interchangeable chat-client pipeline.

```mermaid
flowchart LR
    API["Application API"] --> WF["MAF Workflow"]
    WF --> GATE["Application gate + validation"]
    GATE -->|"Handled"| API
    GATE -->|"Clarification"| AGENT["MAF Agent"]
    SOURCE["Application skill packages"] --> FILES["MAF FileSkillsSource"]
    FILES --> PROVIDER["MAF SkillsProvider"]
    PROVIDER -->|"Context provider + tools"| AGENT
    AGENT --> CLIENT["MAF OpenAIChatCompletionClient"]
    CLIENT --> SDK["OpenAI AsyncOpenAI"]
    SDK --> HUB["BC Gov Hub APIM"]
    CLIENT -->|"Model-requested operation"| TOOL["MAF skill tool"]
    TOOL --> PROVIDER
    PROVIDER -->|"Approved script + host workspace"| RUNNER["Application script runner"]
    PROVIDER -->|"Tool result"| CLIENT
```

The diagram is conceptual: the outer workflow and agent pipeline are separate, and a deterministic gate may return without a model call. Agent middleware wraps a run; chat middleware runs per model request; function middleware intercepts tool calls. MAF supplies interception, while the application implements the policies. Small Claims uses application-written agent/chat telemetry and retries; it does not establish a custom function middleware policy merely by registering the provider. SDK, chat and agent retries can compound latency and request counts.

### Prompt loading, runtime skills and execution

Small Claims directly reads its agent markdown and intake skill markdown into the system instructions. Its `load_agent_instructions()` and `load_skill_instructions()` helpers are application code; they are not MAF tools. Separately, the MAF `SkillsProvider` advertises discovered skills and supplies `load_skill`, `read_skill_resource`, and `run_skill_script`. A model may request those operations through the chat client's tool loop; direct preloading does not prove a native tool was called. Loading instructions does not execute a script.

The configured flags `disable_load_skill_approval=True` and `disable_read_skill_resource_approval=True` turn off approval prompts for those reads; they do not disable the functions. Script approval is separate. The Small Claims runner requires both approval and a host-supplied workspace passed as tool runtime context. Its allowlist, path checks, subprocess environment and timeout are application controls and do not constitute an OS sandbox for arbitrary code. Its normal `/api/chat` path does not provide an approval-resume flow or script workspace, so script execution is not established as an enabled citizen chat action. The PDF endpoint calls the skill-owned renderer through an application adapter without a model/tool call; its filing adapter creates local mock artifacts only.

### Evidence and open work

- **Observed with mocks:** Small Claims tests exercised its real MAF Agent, OpenAI chat client and skill provider against mocked HTTP model responses, including load, resource read and approved script execution for three packages, plus generated artifact checks and denial cases. These tests do not demonstrate live Hub tool calling or live model tool-selection frequency.
- **Not established:** improved answer quality, reliability, latency or cost compared with a direct SDK implementation. A configured framework integration is not itself a measured benefit.
- **Hosting limits:** the Small Claims FastAPI host uses an application JSON-RPC A2A dispatcher; it does not instantiate MAF `A2AExecutor`. Its Foundry wrapper is optional code, not evidence of a deployed Foundry host. Test agent *and workflow* portability, dependencies, identity, networking and runtime semantics before promising a zero-rewrite migration.
- **Provenance limits:** `WorkflowTurnResult.llm_calls=1` labels a clarification invocation; it does not measure individual HTTP requests. Tool loops and retries can yield more than one request.
- **Safety and governance:** MAF hooks, structured outputs, checkpointing and provider abstractions do not independently prove authorization, semantic correctness, durable recovery, privacy or provider feature parity. Implement and verify controls outside prompts, including this repository's trust-zone boundaries.

Use the [Microsoft middleware documentation](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/middleware/?pivots=programming-language-python) and [Python Agent Skills documentation](https://learn.microsoft.com/en-us/agent-framework/agents/skills?pivots=programming-language-python) alongside the pinned package implementation. The earlier sections contain historical API names and proposed patterns; the pinned SDK and the evidence in this update take precedence for the Small Claims implementation.

---

## 1. What MAF Is & Current Maturity (November 2026)

### 1.1 Lineage & Maturity
Microsoft Agent Framework (`microsoft/agent-framework`) is Microsoft's unified, open-source successor to both **Semantic Kernel** and **AutoGen**:
- From **Semantic Kernel**, it inherits enterprise runtime primitives: dependency injection, type safety, middleware pipelines, `IChatClient` / model client abstractions, and OpenTelemetry instrumentation.
- From **AutoGen**, it inherits multi-agent orchestration, graph-based workflows, handoffs, and conversational agent patterns.

| Attribute | Status (November 2026) |
|---|---|
| **Release status** | **v1.0 GA** (released April 2, 2026; RC was February 19, 2026) |
| **First-class languages** | **Python** (`agent-framework-core` + modular extras) and **.NET / C#** (`Microsoft.Agents.AI.*` NuGet packages) — launched concurrently at 1.0 GA |
| **Other languages** | Experimental preview support for **Go** |
| **Developer ecosystem** | Official coding-agent builder skills (`agent-framework-builder-python`, `agent-framework-builder-dotnet`) published in late 2026 |
| **Protocol extensions** | MCP Streamable HTTP built-in; A2A (`agent-framework-a2a` / `Microsoft.Agents.AI.A2A`) and AG-UI (`agent-framework-ag-ui` / `Microsoft.Agents.AI.Hosting.AGUI.AspNetCore`) actively aligned with 1.0 specs (some protocol adapter packages still ship pre-release updates — pin versions in `WP-02`) |

### 1.2 Core Abstractions

| Abstraction | Python (`agent_framework`) | .NET (`Microsoft.Agents.AI`) | Architectural Role in Front Door |
|---|---|---|---|
| **Agent** | `Agent` / `ChatAgent` | `AIAgent` / `ChatClientAgent` | Autonomous reasoning unit bound to a model client, instructions, tools, and context providers. (Also includes an opinionated *Harness Agent* for long-running tasks.) |
| **Model Client** | `AzureOpenAIChatClient`, `AzureOpenAIResponsesClient`, `OpenAIChatCompletionClient` | `IChatClient` (`GetChatClient()` vs `GetResponsesClient()`) | Isolates LLM wire protocol (`/chat/completions` vs `/responses`) from agent logic. |
| **Workflows & Graphs** | `WorkflowBuilder`, `Executor`, `AgentExecutor` | `WorkflowBuilder`, `Executor`, `AgentExecutor` | Directed graph engine combining deterministic code nodes and LLM agents with typed message passing, conditional routing, fan-out/fan-in, supersteps, and checkpointing. |
| **Middleware** | Agent Run, Streaming, Function/Tool, and Chat Client middleware | `AgentRunMiddleware`, Tool/Function middleware, `IChatClient` middleware | Enforces cross-cutting controls outside prompts: policy/trust-zone filtering, tool allowlisting, hop limits, PII guards, and telemetry. |
| **Sessions & Threads** | `AgentSession` (serializable), thread lifecycle hooks (`thread_created`) | `AgentSession` (`SerializeSession` / `DeserializeSessionAsync`) | Manages multi-turn conversation state locally (in-memory or external store like Cosmos DB) or via service-managed history. |
| **Context Providers & Memory** | `AIContextProvider` (`invoking` / `invoked`), `InMemoryHistoryProvider`, `ChatHistoryMemoryProvider`, `FileAgentSkillsProvider` | `AIContextProvider`, `InMemoryHistoryProvider`, `ChatHistoryMemoryProvider` (`Microsoft.Extensions.VectorData`), `AgentSkillsProvider` | Hooks before/after each turn to inject shortlisted manifests, signed `SKILL.md` instructions, RAG references, or session memory without mutating static system prompts. |

---

## 2. Hosting Portability: ACA Plan B vs. Foundry Hosted Agents

A central requirement from `WP-01A` and our November 2026 ALZ experiment is **avoiding throwaway work**: `WP-02` needs to run immediately on **Azure Container Apps (Plan B)** while keeping a clean promotion path to **Microsoft Foundry Hosted Agents** once AI Services Hub enablement (`ai_agent.enabled = true`) or a dedicated spoke policy exemption is approved.

### 2.1 How MAF Enables Adapter-Only Portability
MAF separates **agent/workflow business logic** from **transport/hosting** and **model wire protocol**. This cleanly upgrades the `IntakeAssistant` protocol seam validated in `small-claims-agent-app`:

```mermaid
flowchart TB
    subgraph Core["Shared Core Package (Zero Changes Across Hosts)"]
        WF["MAF Workflow Graph<br/>(Rules -> Search -> Classifier -> AgentExecutor)"]
        Skills["Signed Skill & Reference Provider<br/>(AIContextProvider)"]
        MW["Governance Middleware<br/>(Zone Filter, Tool Allowlist, Hop Cap, OTel)"]
        MCP["MCPStreamableHTTPTool<br/>(APIM /mcp)"]
        A2AC["A2AAgent Client<br/>(Remote Specialists)"]
    end

    subgraph ModelSeam["Swappable Model Client Seam"]
        Chat["ACA Plan B Today:<br/>AzureOpenAIChatClient<br/>(Hub Private APIM /chat/completions)"]
        Resp["Future Foundry / Unblocked Hub:<br/>AzureOpenAIResponsesClient<br/>(/responses or Foundry Project)"]
    end

    subgraph HostSeam["Swappable Hosting Adapter Seam"]
        ACA["ACA Plan B Host:<br/>FastAPI / ASP.NET Core<br/>+ A2AExecutor / MapA2AHttpJson<br/>+ AG-UI + GET /bcgovhealthcheck"]
        Foundry["Foundry Hosted Agent Host:<br/>azure-ai-agentserver-agentframework<br/>from_agent_framework(agent).run()<br/>(Port 8088: /responses, /invocations)"]
    end

    HostSeam --> Core
    Core --> ModelSeam
```

### 2.2 Concrete Hosting Patterns

#### Pattern A: Azure Container Apps (ACA Plan B — Works in BC Gov ALZ Today)
The following is a **proposed Front Door Python host pattern**, not a description of what the Small Claims app already implements. The Small Claims container uses FastAPI/Uvicorn and its own A2A JSON-RPC dispatcher; it does not instantiate `A2AExecutor` or an AG-UI endpoint:
- `GET /bcgovhealthcheck` returning HTTP `200` (required by the BC Gov ALZ perimeter health contract, degrading gracefully if AI dependencies are unavailable).
- Citizen UI / BFF streaming via `agent_framework.ag_ui` (`add_agent_framework_fastapi_endpoint`).
- Standards-compliant A2A v1.0 endpoints via `A2AExecutor` + `a2a-sdk`.
- Outbound model calls via `AzureOpenAIChatClient` pointing to the private Hub APIM endpoint (`ai-services-hub-<env>-apim.azure-api.net`) on `/openai/v1/chat/completions`.

In .NET, the equivalent host is **ASP.NET Core** using `Microsoft.Agents.AI.Hosting`, `MapAGUIServer(...)`, `builder.AddA2AServer(...)` + `app.MapA2AHttpJson(...)`, and `app.MapGet("/bcgovhealthcheck", ...)`.

#### Pattern B: Microsoft Foundry Hosted Agents (Future Target Promotion)
Microsoft Foundry Hosted Agents run containerized custom code inside managed, session-isolated microVM sandboxes with automatic Entra Agent Identity injection and Foundry control-plane routing. Promoting the exact same MAF agent or workflow requires only a thin entrypoint wrapper using the **`azure-ai-agentserver`** protocol libraries:

- **Python (`azure-ai-agentserver-agentframework`):**
  ```python
  from bcgov_front_door.agent import build_front_door_agent
  from azure.ai.agentserver.agentframework import from_agent_framework

  if __name__ == "__main__":
      agent = build_front_door_agent()
      # Exposes Foundry-compatible /responses and /invocations endpoints on port 8088
      from_agent_framework(agent).run()
  ```
- **.NET (`Azure.AI.AgentServer.AgentFramework`):** Equivalent NuGet hosting extension wrapping an `AIAgent` or MAF workflow for the Foundry Responses (`/responses`) and Invocations (`/invocations`) protocols.

#### Portability Assessment

The table below is a proposed target, not a demonstrated zero-change migration. Validate each row in the actual Foundry host, including workflow execution and service integrations.
| Layer | Changes Required Moving ACA Plan B → Foundry Hosted Agents |
|---|---|
| MAF Workflow graph, executors, routing rules | **None** |
| Progressive disclosure (`SKILL.md` / signed Blob provider) | **None** |
| MCP client (`MCPStreamableHTTPTool` → APIM `/mcp`) | **None** |
| A2A client (`A2AAgent` → domain specialists) | **None** |
| Middleware (zone enforcement, hop caps, OTel) | **None** |
| Model client (`AzureOpenAIChatClient` → `AzureOpenAIResponsesClient` / Foundry) | **Config/factory swap only** (1 module) |
| HTTP entrypoint (`FastAPI/Uvicorn` → `from_agent_framework().run()`) | **Container entrypoint swap only** (same repo, separate `Dockerfile` CMD or entrypoint module) |

> **Operational note:** A single repository and container image can support **both** entrypoints (e.g., `entrypoint_aca.py` for ACA Plan B on port `8080` with `/bcgovhealthcheck`, and `entrypoint_foundry.py` for Foundry Hosted Agents on port `8088`), eliminating any fork between spike and target runtimes.

---

## 3. Protocol Support: A2A v1.0, MCP Streamable HTTP & Progressive Disclosure

Our repository invariants strictly separate **A2A v1.0** (agent-to-agent delegation) from **MCP over Streamable HTTP (`/mcp`) via Azure API Management** (agent-to-tool access), with **progressive disclosure** (`manifest → AGENT.md/SKILL.md → references → scoped MCP tools`) as the core scalability mechanism.

### 3.1 A2A v1.0 (Agent-to-Agent Delegation)
MAF treats remote A2A agents as first-class `AIAgent` instances, keeping protocol mechanics out of domain prompts:

- **Consuming remote A2A agents (Front Door → Domain/Specialist Agents):**
  - **Python (`agent-framework-a2a`):** `A2AAgent` wraps a remote A2A endpoint (discovered via `/.well-known/agent-card.json` or our signed capability registry) and exposes standard `.run()` / streaming methods so it can be dropped directly into a `WorkflowBuilder` graph as an executor.
  - **.NET (`Microsoft.Agents.AI.A2A`):** `A2ACardResolver` fetches the remote Agent Card and returns a standard `AIAgent` via `await resolver.GetAIAgentAsync()`.
- **Exposing MAF agents as A2A v1.0 servers (Domain Specialists & External Agent Ingress):**
  - **Python:** `A2AExecutor(agent=my_agent)` (from `agent-framework-a2a`) bridges MAF into the official `a2a-sdk[http-server]>=1.0.0,<2` (`DefaultRequestHandler`, `create_agent_card_routes`, `create_jsonrpc_routes`) on Starlette/FastAPI.
  - **.NET:** `builder.AddA2AServer("domain-agent")` + `app.MapA2AHttpJson("domain-agent", "/a2a/domain-agent")` exposes A2A v1.0 discovery and JSON-RPC/HTTP routes natively in ASP.NET Core.

> **Verification item for `WP-02`:** Validate that `agent-framework-a2a` + `a2a-sdk>=1.0.0` cleanly propagates our custom `contracts-v0.md` unified A2A extension envelope (trace/correlation metadata, trust-zone claims, minimal-context handoff fields) without stripping extension fields.

### 3.2 MCP over Streamable HTTP (`/mcp`) via Azure APIM
- MAF provides **`MCPStreamableHTTPTool`** natively for remote MCP servers communicating over **Streamable HTTP and Server-Sent Events (SSE)** (supporting stateless request/response, persistent session IDs, and streaming progress).
- **APIM AI Gateway fit:** `MCPStreamableHTTPTool` accepts custom HTTP headers (`Authorization: Bearer <token>`, APIM headers, correlation IDs), allowing all tool traffic to terminate at our spoke **Azure API Management (`/mcp`)** for JWT / Entra Agent ID validation, schema enforcement, and rate/quota controls.
- **Distributed tracing:** Current MAF MCP integration (aligned with MCP SDK 2.x lifecycles) automatically propagates W3C OpenTelemetry trace context via MCP `_meta` fields, giving end-to-end spans from Front Door → APIM → MCP Function server.

### 3.3 Mapping Progressive Disclosure to MAF (`manifest → AGENT.md/SKILL.md → references → scoped MCP tools`)
MAF supports the Agent Skills (`SKILL.md`) progressive-disclosure pattern. The Small Claims pinned Python packages use `SkillsProvider(FileSkillsSource(...))` registered as a `ContextProvider`; the following signed-Blob and search stages are proposed Front Door design work, not existing Small Claims functionality:

| Progressive Disclosure Stage | Front Door Architecture Requirement | Native MAF Implementation Pattern |
|---|---|---|
| **Stage 1: Compact Manifest Shortlist** | Query Azure AI Search for top-K Level-1 capability manifests (~100 tokens each) filtered by trust zone and revocation list. | Deterministic `Executor` queries AI Search and passes only the top-K manifest summaries into workflow state / `AIContextProvider` (never stuffing all provincial capabilities into the prompt). |
| **Stage 2: Instructions & Skills (`AGENT.md` / `SKILL.md`)** | Load versioned, **asymmetrically signed** `AGENT.md` / `SKILL.md` bundles from Azure Blob Storage after verifying Key Vault signatures and checking revocation (`<= 60s`). | Extend MAF's `AIContextProvider` (mirroring `FileAgentSkillsProvider`'s `load_skill` tool pattern) with a **Signed Blob Skill Provider** that verifies the cryptographic signature and revocation status *in-process* before exposing the `SKILL.md` body to the model. |
| **Stage 3: Authoritative References** | Load deep statutory/policy references only when the active skill requires them. | Exposed on demand via `read_skill_resource` (or scoped RAG tool) bound to the active skill's verified bundle prefix. |
| **Stage 4: Scoped MCP Tools** | Bind *only* the MCP tools authorized for the selected skill and trust zone — never global tool exposure. | **Function/Tool Middleware** + per-run dynamic tool binding instantiates `MCPStreamableHTTPTool` scoped strictly to the active skill's declared APIM `/mcp` endpoints and blocks any unapproved tool call outside the prompt. |

---

## 4. Deterministic Workflows & Hybrid Orchestration

Our target Front Door orchestration is explicitly **hybrid and bounded**: deterministic rules + semantic shortlisting + lightweight classifier + LLM fallback + **`<= 2` LLM routing hops** + human-in-the-loop (HITL) escalation/checkpoints.

MAF's directed-graph workflow engine (`WorkflowBuilder`) is purpose-built for this pattern and avoids the unpredictability of pure free-form multi-agent chat loops:

### 4.1 Mapping the Front Door Routing Graph to MAF

```mermaid
flowchart LR
    In(["Citizen / Agent<br/>Input"]) --> E1["Executor 1 (Deterministic)<br/>Zone Check, Crisis/Statutory Rules,<br/>Input Guardrails"]
    E1 -- "Rule Match<br/>(0 LLM hops)" --> DetOut["Deterministic Answer /<br/>Direct Escalation"]
    E1 -- "Needs Routing" --> E2["Executor 2 (Deterministic)<br/>Azure AI Search<br/>Level-1 Manifest Shortlist"]
    E2 --> E3["Executor 3 (Lightweight Classifier)<br/>Decision 1.1 / Small Model<br/>(Hop 1)"]
    E3 -- "High Confidence<br/>Domain Match" --> E4["Executor 4 (A2AAgent)<br/>Federated Domain Specialist<br/>(Hop 2 Max)"]
    E3 -- "Ambiguous /<br/>Multi-Domain" --> E5["Executor 5 (AgentExecutor)<br/>Front Door Clarification<br/>(Hop Cap <= 2 Enforced)"]
    E3 -- "High Risk /<br/>Low Confidence" --> HITL["request_info()<br/>HITL Checkpoint /<br/>Human Escalation"]
    E4 --> Out(["Typed Minimal<br/>Response"])
    E5 --> Out
    HITL --> Out
```

### 4.2 Key MAF Workflow Primitives for Front Door
1. **Deterministic Executors (`Executor`):** Pure Python or .NET code nodes handle trust-zone filtering, statutory/crisis rules, Azure AI Search shortlisting, cryptographic skill verification, form validation, and PDF rendering. The LLM never executes these directly, preserving the deterministic action boundary validated in `small-claims-agent-app`.
2. **Enforcing `<= 2` LLM Routing Hops Outside Prompts:** Workflow shared state tracks `llm_hop_count` incremented by middleware on every `AgentExecutor` or `A2AAgent` invocation; conditional edges deterministically route to clarification or human escalation when `llm_hop_count >= 2`.
3. **Supersteps & Durable Checkpointing (`CheckpointManager`):** Workflows execute in discrete synchronized *supersteps*, automatically snapshotting executor states, queued messages, shared state, and pending external requests at each superstep boundary via `WorkflowBuilder.with_checkpointing(storage)`.
   - **Zone 1 (Public):** In-memory ephemeral checkpointing (no unconsented PII persisted).
   - **Zone 2+ (Authenticated):** Backed by Cosmos DB for durable multi-step transactions and restart resilience.
4. **Human-in-the-Loop (`request_info()` & `RequestInfoEvent`):** When an executor hits high uncertainty, legal/eligibility ambiguity, or a Zone 2 confirmation gate (e.g., BCSC CIBA / RFC 9396 action approval), calling `ctx.request_info()` cleanly pauses the graph in `IDLE_WITH_PENDING_REQUESTS`, emits a typed `RequestInfoEvent`, and resumes deterministically when the human/citizen supplies the response.

---

## 5. Observability, Security & BC Gov ALZ Fit

### 5.1 OpenTelemetry & Zero Message-Body Logging (PII Safety)
MAF natively emits traces, metrics, and logs conforming to **OpenTelemetry GenAI Semantic Conventions**:
- **Safe by default:** Sensitive data capture (`enable_sensitive_data` in Python `configure_otel_providers()`, `EnableSensitiveData` in .NET `.UseOpenTelemetry(...)`) defaults to **`False`**. By default, MAF emits **only structural metadata** (span names, latencies, workflow transitions, token counts, finish reasons) — **zero raw prompts, zero citizen messages, and zero tool arguments/outputs**.
- **Production guardrail:** Microsoft explicitly warns that `EnableSensitiveData = true` or `Trace`-level logging exposes raw `ChatMessages`. For BC Gov FOIPPA compliance, our deployment baseline must enforce `ENABLE_SENSITIVE_DATA=false` and minimum log level `Information`/`INFO` across all environments, verified in CI/CD and `WP-03` audits.
- **End-to-end correlation:** W3C Trace Context propagates across FastAPI/ASP.NET Core, MAF workflow spans, `MCPStreamableHTTPTool` (`_meta`), and A2A HTTP headers into Azure Monitor / Application Insights.

### 5.2 Entra Managed Identity, Entra Agent ID & OBO
- **Zero hardcoded secrets (where supported):** MAF model clients and Azure SDK integrations natively accept `DefaultAzureCredential` / Managed Identity.
  - On **ACA Plan B**, the container uses its assigned **User-Assigned Managed Identity** for Key Vault, Blob Storage, and Azure AI Search (and APIM JWT auth where Entra is enabled).
  - *ALZ Hub caveat:* While the BC Gov AI Services Hub currently authenticates tenant OpenAI calls via an APIM subscription key stored in Key Vault (with 90-day expiry per `Enforce-GR-KeyVault`), MAF's `AzureOpenAIChatClient` cleanly supports API-key injection from Key Vault today and seamless switchover to Managed Identity / Entra token auth later.
- **Entra Agent ID & Trust-Boundary Blueprints:** MAF integrates with Microsoft's **Entra Agent ID** model (separate **Agent Identity Blueprints** per trust boundary — Zone 1 public, Zone 2 authenticated citizen, Zone 3 employee) and supports **OAuth 2.0 On-Behalf-Of (OBO)** delegated token flows for user-invoked tool calls.
  - *Open validation (preserved for `WP-05`):* Cross-tenant OBO between **Entra External ID (BCSC OIDC)** and **Entra Agent ID** remains unverified and is explicitly scoped to the `WP-05` 2-day identity spike (with RFC 8693 sender-constrained transaction tokens as Plan B).

### 5.3 Compatibility with `/chat/completions`-Only Gateways (Solving the ALZ Hub Blocker)
In our November 2026 experiment ([alz-ai-hub-experiment-2026-11.md](alz-ai-hub-experiment-2026-11.md) §2.3), live probes against the BC Gov AI Services Hub APIM gateway confirmed:
- `/openai/v1/chat/completions` → **HTTP 200**
- `/openai/v1/responses` → **HTTP 400** (`unsupported_parameter: 'messages'`, broken by `pii-anonymization.xml`)
- `/api/projects` → **HTTP 404** (Foundry Agent Service disabled)

**MAF handles this cleanly via `AzureOpenAIChatClient`:**
- MAF does **not** require `/openai/v1/responses` or `/api/projects` to run agents, workflows, `FileAgentSkillsProvider`, `MCPStreamableHTTPTool`, or `A2AAgent`/`A2AExecutor`.
- **Trade-off to understand:** Using `AzureOpenAIChatClient` means you do not get Foundry server-side hosted tools (hosted Code Interpreter, hosted File Search, hosted MCP). For BC Gov AI Front Door, this is actually **desirable in Zone 1/Zone 2**, because our architecture mandates that all tool execution runs through our private spoke **APIM `/mcp`** gateway and deterministic executors rather than opaque server-side tools.
- Once the Hub team fixes `pii-anonymization.xml` (or Foundry Hosted Agents are enabled), switching to `AzureOpenAIResponsesClient` is a single factory-level change.

### 5.4 BC Gov ALZ Guardrail Checklist

| ALZ Guardrail / Empirical Constraint | MAF Fit |
|---|---|
| `Deny deployment of selected Azure AI Services` | **Compatible:** MAF runs in ACA Plan B today without needing a team-owned Foundry project. |
| Hub private APIM (`ai-services-hub-<env>-apim.azure-api.net`) | **Compatible:** `AzureOpenAIChatClient` accepts custom base URL + private APIM endpoint. |
| ACA ILB (`internal_load_balancer_enabled = true`, app `ingress.external_enabled = true`) | **Compatible:** FastAPI/ASP.NET Core MAF hosts bind standard HTTP/8080 behind ACA ILB. |
| Perimeter health probe (`GET /bcgovhealthcheck` → `200`) | **Compatible:** Handled by the outer FastAPI/ASP.NET Core host, decoupled from LLM availability. |
| `Enforce-GR-KeyVault` (90-day secret expiry) | **Compatible:** Standard Key Vault secret resolution with Managed Identity; no MAF-specific secret storage. |
| FOIPPA s.30.1 data residency (`GlobalStandard` Hub gap) | **Platform-level dependency (not solved by MAF):** Still requires `WP-01A` confirmation of Canada-regional `Standard` model deployments before processing real citizen input. |

---

## 6. Concrete Recommendations for `WP-01A` and `WP-02`

### 6.1 Architectural Decision
**Standardize on Microsoft Agent Framework (MAF 1.0) in Python for `WP-02` (Stage 0 Spike) and as the long-term reference runtime across both ACA Plan B and future Foundry Hosted Agents.**

- **Why Python for `WP-02`:** Matches the already-validated `small-claims-agent-app` ACA Plan B container stack (React + FastAPI), has first-class GA parity in MAF 1.0, pairs directly with `azure-ai-agentserver-agentframework` and `a2a-sdk`, and minimizes friction for AI/RAG/evaluation tooling. (Ministry teams building domain specialist agents in **.NET 9/10** can adopt `Microsoft.Agents.AI` with full A2A v1.0 and MCP interoperability.)

### 6.2 Actions for `WP-01A` (Pre-Spike Gate)
1. **Lock the MAF + ACA Plan B fallback contract:** Record in `WP-01A` exit criteria that `WP-02` will implement the Front Door orchestrator and leaf agents using **MAF 1.0 (`AzureOpenAIChatClient`)** regardless of whether `WP-02` deploys onto **ACA Plan B** or **Foundry Hosted Agents**.
2. **Confirm private APIM reachability from ACA subnets:** Verify that MAF's `AzureOpenAIChatClient` running inside the ACA subnet can reach `ai-services-hub-<env>-apim.azure-api.net` over `privatelink` (not only from the jumpbox).
3. **Track Hub `pii-anonymization.xml` fix & Canada-regional models:** MAF unblocks `/chat/completions` immediately for synthetic spike testing, but `WP-01A` must still resolve: (a) Hub PII-masking compatibility for both `/responses` and intake forms (so citizen names/addresses are not corrupted to `#`), and (b) Canadian-resident (`Standard`) model deployments before `WP-03`.
4. **Verify Decision 1.1 availability:** If the Hub exposes **Microsoft Decision 1.1** over `/chat/completions`, wire it into MAF Workflow Executor 3 as the lightweight routing classifier.

### 6.3 Actions for `WP-02` (Stage 0 3-Day Compatibility Spike)
1. **Structure the spike repo with the 3-layer portability seam:**
   - `core/`: MAF `WorkflowBuilder` graph (rules → AI Search shortlist → classifier/fallback with `<= 2` hop cap), signed-Blob `AIContextProvider`, governance middleware, `MCPStreamableHTTPTool`, and `A2AAgent`.
   - `clients/`: Factory returning `AzureOpenAIChatClient` (targeting Hub `/chat/completions` in spike) with a config toggle for `AzureOpenAIResponsesClient`.
   - `hosts/`: `aca_app.py` (FastAPI + `A2AExecutor` + `GET /bcgovhealthcheck` on port 8080) and a thin `foundry_app.py` (`from_agent_framework(agent).run()` on port 8088) smoke-tested locally to prove adapter-only portability.
2. **Build a thin Signed-Blob `AIContextProvider`:** Do not rely on raw local `FileAgentSkillsProvider` for production-path testing; wrap MAF's `AIContextProvider` to fetch `AGENT.md`/`SKILL.md` from private Blob Storage, verify the Key Vault asymmetric signature, and check the revocation list before injecting instructions.
3. **Verify A2A v1.0 & MCP `_meta` telemetry end-to-end:** Exercise `A2AAgent` → `A2AExecutor` across the Front Door and the Small Claims plus evidence-selected comparison specialists, and `MCPStreamableHTTPTool` → spoke APIM `/mcp` → mocked Azure Functions, confirming W3C trace propagation with `enable_sensitive_data=False`.

### 6.4 Gaps & Open Risks to Track

| Gap / Risk | Severity | Mitigation |
|---|---|---|
| **A2A Python package churn (`agent-framework-a2a` / `a2a-sdk`)** | Medium | Some A2A adapter packages ship rapid pre-release updates around A2A v1.0. Pin exact versions in `WP-02` and add contract tests for our `contracts-v0.md` unified A2A extension envelope. |
| **`FileAgentSkillsProvider` assumes local filesystem** | Medium | Our architecture requires versioned, asymmetrically signed `SKILL.md` bundles in Azure Blob Storage with `<= 60s` revocation. Implement a custom `AIContextProvider` (or sync verified bundles to an immutable local cache with revocation check). |
| **Dual-host health/port differences (ACA vs. Foundry)** | Low | ACA ALZ perimeter expects `GET /bcgovhealthcheck` (`200`) on port 8080; Foundry `azure-ai-agentserver` binds port 8088 (`/responses`, `/invocations`). Keep two thin entrypoint scripts sharing one core package. |
| **Hub APIM PII masking corrupts form-intake fields** | High (for `WP-03`) | Even on `/chat/completions`, per-tenant `pii-anonymization.xml` replaces names/addresses with `#`. Must be scoped or disabled by the Hub team for intake tenants during `WP-01A`. |
| **FOIPPA residency (`GlobalStandard` models in Hub)** | High (for `WP-03`) | MAF is model-agnostic; `WP-02` uses synthetic/non-PII data only, while `WP-01A` must secure Canada-regional `Standard` deployments prior to Zone 1 pilot. |
| **Zone 2 Cross-Tenant OBO (BCSC Entra External ID ↔ Entra Agent ID)** | High (for `WP-05`) | MAF supports standard Entra OBO, but cross-tenant External ID → Agent ID delegation remains unverified. Keep isolated to `WP-05` spike. |

---

## 7. Official Overview Cross-Check (Microsoft Learn, updated 2026-10-28)

Source: [Microsoft Agent Framework Overview](https://learn.microsoft.com/en-us/agent-framework/overview/?pivots=programming-language-python) (Python pivot), plus the linked Harness and Workflows concept pages (fetched November 2026). This section adds what the earlier sections did not cover and records where the official quickstart differs from our BC Gov path.

### 7.1 Four Primary Areas (Official Framing)

| Area | What Microsoft says it is | Front Door relevance |
|---|---|---|
| **Agents** | LLM-driven units that call tools and MCP servers; providers include Microsoft Foundry, Anthropic, Azure OpenAI, OpenAI, Ollama, and others. | Core leaf-agent primitive (§1.2). |
| **Harness Agent** | An opinionated, batteries-included agent for long multi-step work: planning/todos, context compaction, file access and memory, "don't ask again" tool approval, observability. | **New to this doc.** Could accelerate `WP-02` spikes, but its defaults need review before any citizen-facing use (§7.3). |
| **Workflows** | Functional and graph-based execution paths connecting agents and functions. | Matches the deterministic routing graph in §4. Python also has an *experimental* functional API (`@workflow`, `@step`). |
| **Integrations** | Model providers, agent services, tools, context providers, middleware, evaluation, UI frameworks. | Confirms the model-client seam in §2 and §5.3. |

Official guidance on the core decision: **use an agent** for open-ended or conversational work that needs autonomous tool use; **use a workflow** when steps are well-defined or execution order must be explicit; and **if a plain function can handle the task, use the function instead of an agent**. This is the same deterministic-first principle the Front Door already enforces (§4.2, item 1).

### 7.2 Harness Agent: What It Composes

The Harness is a composition of existing MAF building blocks, not a separate runtime. Its default capability matrix (Python `create_harness_agent`, .NET `AsHarnessAgent`, Go `harness.AgentConfig`) is:

| Capability | Default state | Governance note for BC Gov |
|---|---|---|
| Function invocation with iteration limit | On | Set the per-request limit to align with the `<= 2` LLM-hop rule (§4.2, item 2). |
| Per-service-call history persistence | On | Persistence location must match the trust zone (Zone 1 in-memory only, §4.2 item 3). |
| Compaction | On only when token limits or a custom strategy are supplied | Compacted summaries can retain personal data; treat as a PII review item. |
| Todo tracking and plan/execute modes | On | Benign; useful for audit trails. |
| **File memory** | **On (session-scoped)** | **Write-capable persistence of user content. Disable for Zone 1 unless approved.** |
| File access (shared workspace) | Off (opt-in) | Keep off; citizen-facing agents must not get a shared filesystem. |
| **Tool approval, standing and auto-approval rules** | **On** | Auto-approval can bypass human confirmation. Require explicit allowlists; do not accept the default for `WP-05` actions (BCSC/CIBA). |
| OpenTelemetry | On | Still subject to `enable_sensitive_data=False` (§5.1). |
| **Web search** | **On where the chat client supports it** | Sends queries outside the APIM/MCP tool boundary (§5.3). Disable explicitly. |
| Agent Skills | On in .NET and Go; opt-in in Python | Python opt-in is the safer default for the signed-skill provider (§3.3). |
| Background agents | Opt-in (.NET, Python; not Go) | Experimental. Out of scope for `WP-02`. |
| Shell execution | Opt-in (Python, pre-release `agent-framework-tools`) | Excluded by architecture: no shell in citizen-facing agents. |
| Looping | Opt-in, evaluator or predicate driven | Use for bounded re-invocation only; pair with the hop cap. |

**Python release status (per the official note):** `create_harness_agent` is GA; background agents, file access, and looping are **experimental**; shell tooling is in the **pre-release** `agent-framework-tools` package. This aligns with §6.4: keep experimental and pre-release packages in `requirements-foundry.in`, not the core GA requirements.

**Sample pattern (Python):**

```python
from agent_framework import create_harness_agent
from agent_framework.openai import OpenAIChatClient

agent = create_harness_agent(client=OpenAIChatClient(model="gpt-4o"))
session = agent.create_session()
response = await agent.run("...", session=session)
```

Note that this sample uses the OpenAI client, not the BC Gov Hub configuration. For `WP-02`, the same factory should receive the Hub-targeted `OpenAIChatCompletionClient` from §5.3 and §6.3.

**Recommendation:** Evaluate the Harness only as a *reference* for planning and todo patterns in the `WP-02` spike. Do not adopt it as the production orchestrator. Its value is overlap with our own deterministic workflow, and its defaults (file memory, web search, auto-approval) each conflict with a Front Door invariant until explicitly disabled.

### 7.3 Workflow API Choice

| Dimension | Functional (`@workflow`, Python experimental) | Graph (`WorkflowBuilder`, all SDKs) |
|---|---|---|
| Control flow | Native `if`, loops, `asyncio.gather` | Edges and conditions |
| Best for | Sequential pipelines, custom loops | Fixed graphs, fan-out/fan-in, type-validated routing |
| Human-in-the-loop | `ctx.request_info()` | `RequestInfoExecutor` |
| Checkpointing | Per-`@step` result caching | Superstep-boundary checkpoints |

**Recommendation:** Use the **graph API** for the Front Door router. Its typed edges and superstep checkpoints map directly to the `<= 2` hop cap and HITL requirements in §4. Do not use the experimental functional API in the `WP-02` spike, since it is not yet GA. Note that the §4.2 wording on `CheckpointManager` and `with_checkpointing(storage)` predates this page. Verify the exact builder method names against the Workflows checkpoint article before coding.

### 7.4 Language and Packaging Notes

- **Python** and **.NET** are first-class. **Go** is public preview (requires Go 1.26+) and does not implement declarative agents, CodeAct, or functional workflows. Go supports the harness, looping, planning/todos, RAG, chat-history memory, and vector stores.
- **Quickstart packaging differs from §3.** The overview installs a single `agent-framework` package and uses `Agent(client=FoundryChatClient(project_endpoint=..., model=..., credential=AzureCliCredential()))`. That path needs a Foundry project endpoint. The BC Gov Hub currently returns `404` for `/api/projects` (§5.3), so the **Hub path must use the `OpenAIChatCompletionClient` route in §6.3**, not the quickstart client.
- **`.env` files are not loaded automatically.** Call `load_dotenv()` at startup or export variables in the shell. This matters for Key Vault-injected config in ACA: inject secrets as environment variables, not as a checked-in `.env`.
- **Agent Builder skill:** the overview points to the Microsoft-maintained `agent-framework-builder-python` skill for coding agents (confirmed; see §1.1).

### 7.5 Third-Party Systems Disclaimer (Relevant to Data Residency)

The official overview states that using MAF with third-party servers, agents, code, or non-Azure direct models is at the user's risk, with third-party terms applying. It explicitly makes the **deploying team responsible** for reviewing data sent to and received from third-party systems, for data residency and geographic boundaries, and for responsible-AI mitigations (metaprompt, content filters, safety systems). This reinforces the existing FOIPPA residency gap (§6.4) and means that any MCP server, A2A specialist, or model endpoint outside the BC Gov boundary must be classified as a third-party system in the `WP-03` data-flow review.

### 7.6 Open Questions From This Cross-Check

1. Does the Hub's `/chat/completions` path support the Harness's function-invocation loop, including streaming and parallel tool calls? Test in `WP-02`.
2. Can file memory and web search be disabled through `create_harness_agent` options in the pinned version? Confirm before any Zone 1 use.
3. Confirm the checkpoint API names for the graph builder in the pinned GA version (§4.2 vs. the Workflows page).

---

## 8. .NET 10 Hands-On Evidence (`MicrosoftAgentFramework` Workbench)

While `WP-01B` / Small Claims V2 verified the **Python 3.12** MAF 1.0 stack, earlier hands-on prototyping in `/Users/richardfremmerlid/Projects/MicrosoftAgentFramework` (`net10.0`, C#) validated concrete **.NET 10** MAF patterns that directly inform ministry specialist teams choosing .NET (`Microsoft.Agents.AI`) and refine our Front Door design for skills, handoffs, and Zone 2+ persistence.

### 8.1 .NET 10 GA vs. Preview Packaging (`net10.0`)

| Package | Observed Version | Status & Role |
|---|---|---|
| `Microsoft.Agents.AI` | `1.6.1` | GA core (`AIAgent`, `AgentSession`, `AIContextProvider`, `ChatHistoryProvider`, `chatClient.AsAIAgent(...)`) |
| `Microsoft.Agents.AI.OpenAI` | `1.6.1` | GA OpenAI / Azure OpenAI adapter (`AzureOpenAIClient` + `DefaultAzureCredential`) |
| `Microsoft.Agents.AI.Workflows` | `1.6.1` | GA typed graph pipelines (`Executor<TInput, TOutput>`, `AddEdge` compile-time type validation) |
| `Microsoft.Agents.AI.CosmosNoSql` | `1.6.2-preview.260521.1` | **Pre-release** `CosmosChatHistoryProvider` (aligns with Python's pre-release isolation rule: pin and isolate preview persistence packages from GA core) |

### 8.2 Three `SKILL.md` Loading Patterns & Endpoint Compatibility

Hands-on testing across `01_Basics/AgentSkillsExample.cs` and `01_Basics/AgentManifestExample.cs` surfaced a key operational trade-off between tool-based progressive disclosure and direct context injection:

1. **Tool-call `AgentSkillsProvider` has provider-specific friction:** MAF's built-in `AgentSkillsProvider` relies on a `load_skill` tool call, which failed on Gemini's OpenAI-compatible endpoint due to missing `thought_signature` support (even though standard `AIFunctionFactory.Create` function calling worked).
2. **Dynamic `AIContextProvider` (`SkillMdContextProvider`):** Overriding `ProvideAIContextAsync` / `StoreAIContextAsync` injects `SKILL.md` content as `ChatRole.System` messages before each model invocation without tool calls. It composes cleanly in `AIContextProviders` alongside RAG (`TextSearchProvider` in `SimpleRagExample.cs`), keeping `ChatOptions.Instructions` clean when skills refresh dynamically.
3. **Static per-agent instruction embedding (`AgentManifestLoader`):** Parsing `*-agent.md` YAML frontmatter (`dependencies: ["skill:X", "agent:Y"]`) and embedding only each agent's declared skills at construction time (with an explicit per-skill character budget, e.g., `15,000` chars) prevents cross-contamination/role bleed, avoids per-turn tool-call overhead, and keeps the system prompt prefix static for **Prompt Caching**.

**Front Door takeaway:** Retain our signed-Blob `AIContextProvider` / `SkillsProvider` target for Stage 2 progressive disclosure, but keep static per-agent instruction embedding as a proven, zero-tool-call fallback if a model gateway or specialist endpoint exhibits tool-call friction.

### 8.3 Declarative Agent Manifests, Typed Classification & Host-Enforced Handoffs

`AgentManifestExample.cs` and `StructuredOutputExample.cs` demonstrate two complementary patterns for enforcing **Principle 4 (trust boundaries outside prompts)** and **Principle 5 (typed, minimal-context handoffs)**:

- **Manifest-to-`AIAgent` isolation:** `AgentManifestLoader` indexes `*-agent.md` manifests, builds one isolated `AIAgent` per manifest (respecting `disable-model-invocation`), and scopes each agent strictly to its declared `dependencies`.
- **Host-enforced `AllowedHandoffs` + Handoff Envelope:** Rather than relying on free-form LLM manager/Magentic orchestration, the C# host enforces an explicit transition allowlist (`AllowedHandoffs`), validates the handoff target, creates a fresh `AgentSession` for the receiving agent, and passes a structured **handoff envelope** (originating agent, reason, recent transcript, latest user message) so the specialist never starts blind.
- **Typed routing via `RunAsync<T>`:** `StructuredOutputExample.cs` shows `_mafAgent.RunAsync<IntakeClassification>(message)` returning a strongly typed C# record (including `ExistingVibeCodedPrototypeDetected` and `RecommendedHandoffAgent`), replacing fragile text-marker parsing (`[HANDOFF:name]`) whenever the target model endpoint supports structured JSON output.

### 8.4 Zone 2+ Persistent History & Full Session Serialization (`02_ChatHistory`)

The `02_ChatHistory` workbench validated three concrete Azure persistence patterns using `DefaultAzureCredential` (Managed Identity, zero hardcoded secrets):

1. **`CosmosChatHistoryProvider` (`CosmosDbChatHistoryExample.cs`):** Built-in provider partitioned by `State(conversationId, tenantId, userId)` via `stateInitializer`. Exposes **`MessageTtlSeconds`** (e.g., `86400`s for 24-hour retention), `MaxMessagesToRetrieve`, `MaxBatchSize`, `MaxItemCount`, and input/output message filters—directly supporting Zone 2+ FOIPPA retention minimization.
2. **Custom `BlobChatHistoryProvider` (`BlobChatHistoryProvider.cs`):** Extends `ChatHistoryProvider` with `ProviderSessionState<State>` to store message timelines at `{tenantId}/users/{userId}/{conversationId}.json`.
3. **Full `AgentSession` serialization (`BlobSessionStore.cs`):** Uses `agent.SerializeSessionAsync(session, _jsonOptions)` and `agent.DeserializeSessionAsync(doc.RootElement, _jsonOptions)` to persist the *entire* `AgentSession` (including provider state, not just raw chat messages) to Blob Storage for container-restart resilience.

---

## Sources

- **Microsoft Agent Framework — Overview (Microsoft Learn, updated 2026-10-28):** https://learn.microsoft.com/en-us/agent-framework/overview/?pivots=programming-language-python
- **Microsoft Agent Framework — Agent Harness concept (updated 2026-11-01):** https://learn.microsoft.com/en-us/agent-framework/concepts/harness
- **Microsoft Agent Framework — Workflow concepts (updated 2026-10-28):** https://learn.microsoft.com/en-us/agent-framework/concepts/workflows/
- **Microsoft Agent Framework — Official Documentation (Microsoft Learn):** https://learn.microsoft.com/en-us/agents/
- **Microsoft Agent Framework — GitHub Repository (Python, .NET, Go):** https://github.com/microsoft/agent-framework
- **Microsoft Agent Framework — Hosting in ASP.NET Core (`Microsoft.Agents.AI.Hosting`):** https://learn.microsoft.com/en-us/agent-framework/user-guide/hosting/
- **Microsoft Agent Framework — Workflows, Checkpointing & Human-in-the-Loop:** https://learn.microsoft.com/en-us/agent-framework/user-guide/workflows/
- **Microsoft Agent Framework — Middleware, Sessions & Context Providers:** https://learn.microsoft.com/en-us/agent-framework/user-guide/agents/
- **Microsoft Agent Framework — OpenTelemetry Observability & Sensitive Data Controls:** https://learn.microsoft.com/en-us/agent-framework/user-guide/observability/
- **Microsoft Agent Framework — Agent Skills (`SKILL.md` / Progressive Disclosure):** https://agentskills.io/ and https://github.com/microsoft/agent-framework
- **Microsoft Foundry Hosted Agents & `azure-ai-agentserver` Protocol Libraries:** https://learn.microsoft.com/en-us/azure/ai-foundry/agents/concepts/hosted-agents
- **Microsoft Entra Agent ID & Agent Identity Blueprints:** https://learn.microsoft.com/en-us/entra/agent-id/
- **BC Gov Empirical ALZ & AI Services Hub Baseline (Internal Workbench):** [alz-ai-hub-experiment-2026-11.md](alz-ai-hub-experiment-2026-11.md)
- **BC Gov Work Packages (Internal Workbench):** [wp-01a-alz-ai-hub-enablement.md](../work-packages/wp-01a-alz-ai-hub-enablement.md) and [work-packages/README.md](../work-packages/README.md)
