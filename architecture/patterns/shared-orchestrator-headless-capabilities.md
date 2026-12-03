# Runtime Pattern: Shared Orchestrator and Headless Capabilities

> **Status:** General target pattern, not a requirement to deploy every capability together.
>
> **Related guidance:** [Application architecture](../application-architecture.md#agent-implementation-and-runtime-selection) • [Federated business domain candidates](../business-architecture.md#federated-business-domain-candidates-selection-pending) • [A2A and MCP contracts](../contracts-v0.md)

## 1. Pattern

Use a shared, channel-facing application and orchestrator to receive requests, apply common admission and routing policy, and invoke multiple headless domain capabilities. A headless capability has no separate citizen-facing UI; it owns a bounded outcome, instructions and references, evaluation evidence, and an accountable service owner. It may run as a module in a shared host or as a separately deployed service.

```mermaid
flowchart LR
    U[Citizen or external agent] --> E[Shared experience and orchestrator]
    E --> R[Runtime capability registry]
    R -->|eligible capability| C1[Headless capability: Courts]
    R -->|eligible capability| C2[Headless capability: Housing]
    R -->|eligible capability| C3[Headless capability: Benefits]
    C1 --> G[APIM-governed MCP tools and APIs]
    C2 --> G
    C3 --> G
    G --> S[Ministry systems and authoritative sources]
    E --> H[Human service route]
    C1 --> H
    C2 --> H
    C3 --> H
```

The diagram shows logical capability boundaries, not a requirement for one process, container, or network hop per capability. One shared application can host multiple bounded capabilities when their operational and trust requirements fit. The front door remains shared even when some capabilities need independent runtimes or domain-level orchestration.

## 2. Boundaries that remain separate

- **Experience versus capability:** Keep channel presentation and shared request orchestration separate from domain-owned rules, knowledge, and outcomes. A capability should be callable without requiring its own citizen UI.
- **Logical ownership versus deployment count:** Preserve a unique capability identity, owner, manifest, trust-zone eligibility, approval/version, evaluation set, and escalation route even when several capabilities share one deployable.
- **Agent delegation versus tool use:** Use **A2A v1.0** for agent-to-agent delegation. Use **MCP over Streamable HTTP (`/mcp`) through APIM** for agent-to-tool/data access. Ordinary deterministic workflow steps within a capability are not separate agents and need not be wrapped in agent protocols.
- **Discovery versus authorization:** Registry selection only finds eligible candidates; enforce identity, zone, audience, permissions, and approval before invocation and again at protected resources.
- **Shared policy versus domain authority:** Centralize admission, budgets, tracing, common contracts, and cross-domain routing. Keep domain rules, authoritative references, evaluations, and release approval with their accountable owners.

## 3. Decide what to deploy together

| Deployment choice | Prefer when | Main trade-off |
|---|---|---|
| **Several headless capabilities in one application/runtime** | They share a trust zone, operational owner, release cadence, scaling profile, availability needs, and compatible data/network controls. The runtime can isolate configuration, permissions, budgets, and failures by capability. | Fewer app shells and less duplicated operations, but releases and incidents share a larger blast radius; one capability's load must not starve others. |
| **Shared front door with separately deployed domain/specialist agents** | A domain needs independent ownership or release, a different scaling/availability profile, stronger isolation, distinct dependencies, or a separately managed stateful runtime. | Clearer isolation and lifecycle, at the cost of more deployments, network paths, contracts, monitoring, and operational coordination. |
| **Domain orchestrator behind the shared front door** | A domain has enough capabilities and local rules to justify its own deterministic discovery and orchestration boundary. | Preserves domain autonomy but adds a routing layer. Keep routing bounded and deterministic where possible; do not add an LLM hop merely to mirror an organizational hierarchy. |

Split a capability into its own deployment when evidence shows that trust boundary, data classification, ownership, independent scaling/release, state handling, availability, or blast-radius requirements cannot be met safely in the shared runtime. Do not create a deployment solely because a capability is called an "agent." Conversely, co-hosting does not justify shared credentials, shared mutable conversation state, broad permissions, or coupled approval.

## 4. Request flow and controls

1. The shared ingress authenticates or classifies the caller, bounds the request, and applies the relevant trust-zone and admission policy.
2. The orchestrator uses the runtime registry to find approved candidates. It exposes only the minimum context and invokes deterministic workflow steps through an internal interface; when delegating to another agent, it uses the A2A v1.0 boundary.
3. The selected capability applies its own deterministic rules, loads only the necessary signed instructions/references, and requests tools only through APIM-governed MCP or approved APIs.
4. The capability returns a typed result with source/version provenance, outcome, and escalation state. The orchestrator validates it and presents a coherent response without erasing domain attribution.
5. Shared-host deployments enforce per-capability identity, budgets, concurrency limits, circuit breakers, telemetry attribution, and revocation. Independently deployed capabilities additionally enforce their own ingress and workload identity controls.

The shared orchestrator is not a universal business agent: it should route and coordinate, not absorb every ministry's rules, become the authority for domain content, or gain blanket access to all ministry systems.

## 5. Failure and scale considerations

- Apply one aggregate deadline and budget across the orchestration; do not let nested capabilities multiply retries or model calls.
- Bound concurrency and resource use by capability so a noisy or failed component cannot exhaust the shared runtime.
- Fail closed for unavailable identity, authorization, approval, revocation, or required safety checks. Degrade to reviewed deterministic guidance or the named human route where appropriate.
- Keep shared hosts stateless where possible. Any persisted state must be purpose-bound, access-controlled, retention-governed, and isolated by citizen and capability.
- Evaluate both the shared application and each capability: routing correctness, business-rule outcomes, provenance, isolation, failure handling, and human escalation.

## 5a. Fewer front-end applications (observed benefit)

A shared front end removes per-agent UI work (accessibility, B.C. Design System, branding, test burden), but only for some capabilities. The JAG-CSO planning review (`JAG-CSO-Assistant/docs/apps/front-door-agent-app/planning/headless-agents/`, model-generated, not human reviewed, no code verified) concluded "feasible only for some agents" and rejects "most agents lose their UI" as unsupported. `nr-ai-form` shows the same shape in practice: one gateway and chat surface for conversation and form-support agents.

| Tier | Fit | Example in the reference POCs |
|---|---|---|
| 1. Headless chat / RAG search | Conversational and knowledge-search agents; bounded text, citations, attribution, human escalation | Small Claims text interface; NR conversation agent over Azure AI Search |
| 2. Declarative form / turn-taking workflow | Form processors and step-by-step (take-turns) workflows with a versioned schema; domain API owns validation and decisions | eDivorce prequalification; NR form-support agent |
| 3. Own UI | Document workflows, rich case state, specialist or teaching tools | Court Binder, Small Claims intake/PDF, MAF test bench |

Default to tiers 1 and 2 for new capabilities (chat, RAG search, form processing, turn-taking workflows) and require a recorded reason for tier 3. The JAG-CSO plan tests this with four experiments: render the divorce checker in the shared UI (E1), a bounded Small Claims text interaction (E2), a shared versioned theme package (E3), and a schema stress test with the seven-step Small Claims intake to find where the boundary lies (E4). Finding that the intake stays tier 3 counts as success. Keep the shared UI aligned with federation: domain front doors may reuse the same renderer and contracts, so one central shell need not render every ministry's workflows.

- Keep presentation (shared UI) separate from domain rules: the schema describes the form, the domain API validates every submission and owns findings, including direct calls that bypass the renderer.
- Declare `ui` (mode, contract version, schema/submit paths, fallback URL, required features) in the capability manifest alongside `invocation`; the shell must detect unsupported features before collecting answers and link out to the domain UI.
- Share a versioned theme package (tokens, BC Sans, marks, header/footer) consumed locally so linked apps stay usable when the front door is down; do not host the theme live.
- Data path is a decision: front-door-served code still touches answers, so sensitive domains may need domain-owned collection.
- Trade-off: the shared UI becomes a platform product with an owner, and schema governance, compatibility and fallback work can exceed the savings. Count concrete blockers rather than percentages.

## 6. BC Government Front Door fit

The BC.Gov Front Door is the shared citizen-facing orchestrator. Domains may publish multiple headless capabilities, co-host compatible capabilities, or expose independently deployed specialists through the same governed registry and contracts. This pattern complements federated ownership: central routing and common assurance do not transfer the ministry's authority for its content, rules, or service outcome to the front door.
