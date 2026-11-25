# Runtime Pattern: Choosing Agent Orchestration Patterns

> **Purpose:** Choose the smallest orchestration pattern that reliably completes a bounded business outcome. More agents are not inherently better.
>
> **Related patterns:** [Know → Decide → Reason](know-decide-reason-pattern.md) • [Shared orchestrator and headless capabilities](shared-orchestrator-headless-capabilities.md) • [MAF specialist workflow sequence](maf-specialist-workflow-sequence.md)
>
> **Status:** Architecture guidance synthesized from Microsoft documentation and a Microsoft Tech Community article; not a product mandate or approval to automate a government decision.

## 1. Separate the orchestration pattern from the platform

The orchestration pattern defines **how work is divided, routed, reviewed, and completed**. The hosting platform provides capabilities such as model access, agent runtime, identity, tools, monitoring, and publishing. Do not select Foundry merely because a workflow is multi-agent, or assume a pattern requires Foundry: apply the same business and control design whether a capability runs in the current MAF-on-ACA baseline, a later approved Foundry host, or a Zone 3 Copilot Studio workflow.

Microsoft Foundry Agent Service is a separate build/runtime choice: Microsoft documents prompt agents, hosted agents, voice-based prompt agents, and using the Responses API from an agent hosted elsewhere. These options change how much application code and infrastructure a team operates; they do not determine whether the workflow should be sequential, handoff-based, concurrent, group chat, or Magentic. Do not confuse Foundry's preview **Microsoft Copilot harness** for prompt agents with **Copilot Studio**, which is a separate product and authoring experience.

## 2. Start with the least complex option

Use deterministic software, authoritative content, an API/workflow, or human service if that fully meets the need. If reasoning is needed, start with one bounded agent and a small set of approved knowledge and tools. Add another agent only when the work has distinct expertise, knowledge or tool boundaries, security requirements, independent ownership/evaluation, or genuine parallel work that a single agent cannot safely or reliably handle.

| Pattern | Shape | Use when | BC Government guardrail |
|---|---|---|---|
| **Single agent with tools** | One bounded agent handles a task in one domain. | The task has a coherent purpose, knowledge set, and tool set. This is the default when an agent is justified. | Keep statutory rules and access checks deterministic; do not make a model the authority for a consequential outcome. |
| **[Sequential workflow](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/sequential)** | A known series of steps passes typed outputs forward. | Stages have dependencies, a fixed order, or a defined human approval point. | Encode mandatory transitions and approvals as workflow rules, not as instructions for agents to negotiate. Validate each stage's output before passing it on. |
| **[Handoff orchestration](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/handoff?pivots=programming-language-python)** | An active agent transfers control and task ownership to another specialist; the receiving agent continues the conversation. | Work needs dynamic transfer among specialists, and shared context is appropriate for every participant. | Do not equate this with centrally managed Front Door routing. MAF `HandoffBuilder` is a peer mesh with shared conversation context; see the implementation notes below. For public BC services, prefer deterministic eligibility and controlled handoff over unconstrained agent-to-agent routing. |
| **[Concurrent fan-out / fan-in](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/concurrent)** | Independent specialists work in parallel; a coordinator validates and combines structured findings. | Subtasks are independent and parallel work materially improves timeliness or coverage. | Define how disagreement is detected and resolved before running the fan-out. Bound parallel calls and cost. Specialists return findings, not competing writes to a system of record; a deterministic workflow or authorized person owns any commit. |
| **[Group chat / maker-checker](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/group-chat)** | A coordinator lets a creator and one or more reviewers iterate against explicit criteria. | A bounded draft/review task benefits from critique, such as identifying missing evidence or checking a draft against a checklist. | Set reviewer criteria, iteration and token limits, unresolved-issue behavior, and a human decision owner. A model's approval is not legal, policy, or statutory authorization. Avoid open-ended debate for citizen service. |
| **[Dynamic planning / Magentic](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/magentic)** | A manager creates and revises a plan, assigning specialists as it learns. | The task is genuinely open-ended and the next useful step cannot be predetermined. | Highest variability in latency, cost, state, and behavior. Restrict to a bounded, observable environment with least-privilege tools, durable checkpoints, loop/deadline limits, and human approval before consequential actions. Do not use for routine, time-sensitive, or high-impact public decisions merely to gain autonomy. |

These shapes can be combined. For example, a deterministic workflow can perform eligibility and policy checks, hand off to one specialist, and place a human approval gate before a consequential action. Keep the LLM work bounded inside explicit workflow boundaries.

## 3. MAF HandoffBuilder implementation notes

The Microsoft Agent Framework handoff implementation is not a central supervisor pattern. Participants are connected in a mesh; by default every participant can hand off to every other participant. Adding explicit handoff rules restricts which agent may take control next, but the mesh remains so agents can share conversation history. The receiving agent takes ownership of the task. This differs from an **agent-as-tool** design, where a parent retains responsibility and calls a specialist for a bounded subtask.

```text
BC Front Door: caller → deterministic eligibility/router → one approved domain agent → typed result
MAF HandoffBuilder: agent ↔ agent ↔ agent (shared conversation context; control may move between peers)
```

The implementation has specific implications for this architecture:

- **Context:** The MAF handoff workflow shares conversation context across participants. This is broader than the BC principle of typed, minimal-context delegation. Do not connect agents across domains or trust zones with `HandoffBuilder` unless that context sharing is explicitly approved, minimized, and tested. Prefer the Front Door's controlled routing and a server-minted A2A v1.0 handoff where context must be narrowed.
- **Topology and authority:** Define and test allowed transitions; never rely on the default all-to-all routing. Handoff rules constrain workflow transitions but are not identity or resource authorization. Re-check caller, zone, capability approval, and tool permission at every protected boundary.
- **Interaction and autonomy:** Handoff is interactive by default: when an agent responds without handing off, the workflow may return a request for user input. Autonomous continuation is documented as experimental and can continue for multiple turns; do not enable it for public or consequential work without explicit turn/deadline limits, termination conditions, and an approved human-control design.
- **Approvals and durable state:** Tool-approval pauses and checkpointing can support workflows that wait for a person, but a framework approval event is not a substitute for the BC service's action-bound citizen confirmation, authorized human approval, records, or retention requirements. Validate checkpoint identity, expiry, replay behavior, and state protection before use.
- **Framework constraints:** The documented handoff workflow supports `Agent` participants that can execute local tools. It is an in-process orchestration capability, not a replacement for A2A federation between independently governed services; use A2A v1.0 for that boundary and MCP through APIM for tool/data access.

For the public Front Door, a centrally controlled router or deterministic workflow that selects one authorized specialist and retains responsibility is usually a closer fit than a free-moving mesh. Use the MAF handoff implementation only when its shared context, peer control transfer, and interactive behavior fit the bounded capability and its trust boundary.

## 4. Front Door fit and protocol boundaries

For a typical public informational request, prefer:

```text
Caller → deterministic admission and eligible-capability filters
       → one domain/specialist handoff (A2A v1.0)
       → grounded typed result with provenance
       → response, clarification, or named human route
```

An intermediate domain router may resolve local rules and registry entries without adding another LLM call. Keep synchronous delegation within the current target of at most two LLM hops, and the Zone 1 public path to at most one specialist per turn. Tools and data access use MCP over Streamable HTTP (`/mcp`) through APIM; MCP is not a substitute for agent-to-agent delegation. Pass only purpose-bound context and validate each result before it becomes input to another stage.

**Dispatcher contract.** Evaluate in this order: authenticated caller context → eligibility filters (zone, approval, health, revocation) → deterministic match → eligible shortlist → optional classifier → membership recheck against the shortlist → invocation authorization. An empty shortlist, malformed classifier output, timeout and ambiguity each map to a deterministic outcome (clarify, named human route, or no match), never to an unfiltered fallback. Classifier confidence is a model output, not authorization or a calibrated probability. Permit concurrent fan-out only for explicitly approved workflows, with one aggregate deadline and defined partial-failure behaviour. The reference implementation (nr-ai-form) validates classifier picks against enabled executors only; Front Door adds the policy filters before the classifier.

**When A2A is required.** Use A2A when the orchestrator calls an independently owned, deployed or governed agent, or crosses a zone or ministry boundary. In-process or same-pod specialists owned by one team need not use A2A (nr-ai-form's localhost calls are of this kind, though its custom `/invoke` is not A2A v1.0). MCP is for tools and data, not agent delegation.

## 5. Decision checklist

Before adding another agent or choosing an orchestration shape, record:

1. The business outcome and why deterministic software, one agent, or a human route is insufficient.
2. The distinct responsibility, knowledge, tools, owner, trust zone, and evaluation evidence for each agent.
3. Whether steps are ordered, independent, routed to one specialist, reviewed iteratively, or truly unpredictable.
4. How outputs are typed, validated, attributed to sources, and reconciled when they conflict.
5. Who owns state and system-of-record writes; which actions require citizen confirmation or an authorized human.
6. Aggregate deadline, hop count, call/token budget, concurrency, retries, failure behavior, and cost attribution.
7. Identity and authorization at every boundary, minimum context transfer, and a trace that connects the request, agents, tools, approvals, and outcome.

If these questions do not justify the added coordination, keep the capability as one agent or a deterministic workflow. A multi-agent design is successful when it improves a measured service outcome without weakening authority, explainability, accessibility, or safe human escalation.

## References

- Jon Eric Eubanks, [“Transforming Solo Agents to Collaborative Teams: Choosing Multi-Agent Patterns in Microsoft Foundry”](https://techcommunity.microsoft.com/blog/educatordeveloperblog/transforming-solo-agents-to-collaborative-teams-choosing-multi-agent-patterns-in/4555465), Microsoft Tech Community, published September 2026; reviewed 2026-11-24. Community article, useful as a pattern overview, not a normative platform contract.
- [Workflow orchestrations in Agent Framework](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/), Microsoft Learn; links to the pattern-specific pages above. Reviewed 2026-11-24.
- [Handoff orchestration in Agent Framework (Python)](https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/handoff?pivots=programming-language-python), Microsoft Learn; documents the HandoffBuilder mesh, route configuration, shared conversation context, interactive pauses, optional autonomous mode, approval events, and checkpointing. Updated 2026-10-15; reviewed 2026-11-24.
- [What is Microsoft Foundry Agent Service?](https://learn.microsoft.com/en-us/azure/foundry/agents/overview), Microsoft Learn; describes prompt agents, hosted agents, voice-based prompt agents, and the Responses API as distinct build/runtime options. Updated 2026-10-26; reviewed 2026-11-24.
- [AI agent orchestration patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns), Azure Architecture Center; describes orchestration choices, human-in-the-loop, and cost/reliability trade-offs.
- [Architecture principles](../../06-architecture-principles.md) and [contracts v0](../contracts-v0.md) define the BC Government-specific trust, protocol, and execution constraints applied here.
