# Runtime Pattern: MAF 1.0 V2 Specialist Workflow Sequence

> **Editable Mermaid source:** [diagrams/maf-specialist-workflow-sequence.mmd](../../diagrams/maf-specialist-workflow-sequence.mmd)
>
> **Companion deployment view:** [ACA Plan B + MAF 1.0 ALZ Deployment](aca-maf-plan-b-deployment.md)
>
> **Reference implementation:** `small-claims-agent-app` V2 (`WP-01B`, `JAG-CSO-Assistant`).

## 1. End-to-End Turn Sequence (`TurnGateExecutor` → `StepValidatorExecutor` → `ClarifyAgentExecutor`)

```mermaid
sequenceDiagram
    autonumber

    actor U as Citizen / Caller<br/>(React UI, Front Door A2A, or Foundry Host)

    box rgb(235, 245, 251) Layer 3: hosts/ (ACA FastAPI, A2A /a2a, or Foundry PORT=8088)
        participant Host as FastAPI / A2A / Foundry Host<br/>(POST /api/chat, /api/render)
    end

    box rgb(234, 250, 241) Layer 1: core/ (MAF 1.0 — Zero Host Imports)
        participant Gate as TurnGateExecutor<br/>(RuleTurnGate / Future Decision 1.1)
        participant Val as StepValidatorExecutor<br/>(step-rules.json: Regex, Choices, FAQs)
        participant Agent as ClarifyAgentExecutor<br/>(MAF 1.0 Agent + Middleware)
        participant Skills as SkillsProvider<br/>(AGENT.md, SKILL.md, step-rules.json)
    end

    box rgb(245, 238, 248) Layer 2: clients/ & External Services
        participant Client as OpenAIChatCompletionClient<br/>(api-version default_query, 429 Backoff)
        participant Hub as BC Gov AI Services Hub<br/>(Private APIM /chat/completions)
        participant PDF as Deterministic Renderer<br/>(app/render/ — 0 LLM Hops)
    end

    box rgb(254, 249, 231) Observability
        participant OTel as Azure Monitor / App Insights<br/>(Metadata Only — Zero PII)
    end

    rect rgb(248, 251, 254)
        Note right of U: 1. Intake Turn & Request Validation
        U->>Host: POST /api/chat (message, step_id, captured_fields, last_issue)
        Host->>Host: Validate step_id & field caps (422 on invalid input)
    end

    alt AI_ENABLED = false (Scripted Mode)
        Host-->>U: ChatResponse(reply=None, ai=False) — browser uses scripted help
    else AI_ENABLED = true (MAF 1.0 Deterministic-First WorkflowBuilder Graph)
        Host->>Gate: Run SmallClaimsWorkflowRunner(request)

        rect rgb(246, 252, 248)
            Note over Gate: 2. Stage 1 — Policy & Statutory Turn Gate (0 LLM Calls)
            Gate->>Gate: Classify boundaries (RuleTurnGate today,<br/>Decision 1.1 /systemone drop-in after WP-01A)
        end

        alt Statutory Limit ($5k CRT / $35k) / Legal-Advice / Human Escalation
            Gate-->>Host: Short-circuit reviewed policy or human-escalation reply
            Host->>OTel: Emit span (route=turn_gate, llm_calls=0, no bodies)
            Host-->>U: ChatResponse(reply=..., ai=True)
        else Stage 2 — Deterministic Field, Choice & FAQ Validation (<50ms, 0 LLM Calls)
            Gate->>Val: Forward turn to StepValidatorExecutor
            Val->>Skills: Read step-rules.json for active step_id
            Skills-->>Val: Valid choices, aliases, regexes (postal/phone/name), FAQs

            alt Valid Choice / Alias / Regex or Format Mismatch or Reviewed FAQ
                Val-->>Host: Normalized value, format hint with valid choices, or reviewed FAQ reply
                Host->>OTel: Emit span (route=validator, llm_calls=0, no bodies)
                Host-->>U: ChatResponse(reply=..., ai=True)
            else Genuine Open-Ended Question → Stage 3 Governed LLM Clarification
                Val->>Agent: Dispatch to ClarifyAgentExecutor (with step valid choices)
                Agent->>Skills: Load grounded AGENT.md & SKILL.md instructions
                Skills-->>Agent: Progressive-disclosure context (PROMPT_VERSION)

                rect rgb(251, 248, 253)
                    Note over Agent,Hub: 3. Governed LLM Call via MAF Middleware
                    Agent->>Client: Invoke chat completion (max_completion_tokens)
                    Client->>Hub: POST /openai/v1/chat/completions<br/>(Private APIM privatelink, api-key)
                    alt HTTP 200 OK
                        Hub-->>Client: Clarification reply + token usage
                        Client->>OTel: Emit latency & token counts (enable_sensitive_data=False)
                        Client-->>Agent: Reply text
                        Agent-->>Host: Bounded reply (<= 3 short sentences, constrained to valid choices)
                        Host-->>U: ChatResponse(reply=..., ai=True)
                    else HTTP 429 (Retries Exhausted) / Timeout / Hub Error
                        Hub-->>Client: Error / Unavailable
                        Client->>OTel: Emit warning (status/error type only, no prompt body)
                        Client-->>Host: Raise AssistantUnavailable
                        Host-->>U: ChatResponse(reply=None, ai=False) — graceful scripted fallback
                    end
                end
            end
        end
    end

    rect rgb(254, 253, 245)
        Note right of U: 4. Deterministic Action Boundary (Never Invoked by LLM)
        U->>Host: POST /api/render (canonical case JSON)
        Host->>PDF: validate_ready_for_pdf() + render_pdf_package()
        PDF-->>Host: notice-of-claim-package.pdf
        Host-->>U: 200 OK (application/pdf)
    end
```

## 2. Deterministic-First Hybrid Pattern ("Old-World" Controls + "New-World" AI)

A core lesson from the Small Claims V2 MAF implementation is **not to replace proven deterministic software controls with generative LLMs**, but to compose them inside a single MAF 1.0 `WorkflowBuilder` graph (`TurnGateExecutor` → `StepValidatorExecutor` → `ClarifyAgentExecutor`):

| Stage | Mechanism | Handles | LLM Calls | Latency / Benefit |
|---|---|---|---:|---|
| **1. `TurnGateExecutor`** | `RuleTurnGate` always; optional **Decision 1.1** classifier after `WP-01A` | Statutory thresholds (`$5,000` CRT / `$35,000` Small Claims), legal-advice refusal, explicit human escalation, fuzzy intent routing | **0** *(or 1 fast classifier call)* | `~140 ms` verified live over Bastion; non-improvised legal/policy boundaries |
| **2. `StepValidatorExecutor`** | Declarative `step-rules.json` (versioned inside the skill bundle) | Exact choices, aliases (`"my company"` → `Organization`), Canadian postal codes, 10-digit phones, full legal names, reviewed per-step FAQs | **0** | `< 50 ms`; zero hallucinated choices or formats; auditable & SME-reviewable |
| **3. `ClarifyAgentExecutor`** | MAF 1.0 `Agent` + `SkillsProvider` + `OpenAIChatCompletionClient` | Genuine out-of-the-box citizen nuance (e.g., *"I'm a sole proprietor DBA Acme — is that Individual or Organization?"*) | **1** | Constrained by the active step's `choices` and `invalid_reply` from `step-rules.json` so the LLM never contradicts deterministic rules |
| **4. Deterministic Action Boundary** | `app/render/` (`POST /api/render`) or scoped APIM `/mcp` tools | Form validation, PDF generation, fee calculation, systems of record | **0** | Strict separation between conversational guidance and authoritative output |

## 3. Additional Properties Verified

- **Skill-Owned Declarative Rules & Host Portability:** Keeping `step-rules.json` inside `agent/skills/<skill>/assets/` and `validators.py` inside `core/` (zero FastAPI/host imports) aligns with Progressive Disclosure (`ADR-003`) and Key Vault Signed Skill Bundles (`ADR-012`)—the same deterministic validation is required on React/API, A2A and Foundry hosts; cross-host parity remains unverified until each enabled route is exercised by negative tests.
- **Graceful Degradation & Health Safety:** Any Hub timeout or exhausted HTTP 429 retry raises `AssistantUnavailable` and falls back cleanly to scripted help (`ai: False`) while keeping `GET /bcgovhealthcheck` at HTTP `200`.
- **PII-Free Observability:** MAF OpenTelemetry runs with `enable_sensitive_data=False` so Azure Monitor receives latency, route (`turn_gate` / `validator` / `llm`), and token metadata only—never citizen prompts or replies.

## Technology Profiles Referenced

[MAF 1.0](../technologies/microsoft-agent-framework.md) • [Hosting profiles](../technologies/hosting-profiles-aca-vs-foundry.md) • [Decision 1.1](../technologies/microsoft-decision-1-1.md) • [AI Services Hub](../technologies/bc-gov-ai-services-hub.md) • [APIM AI Gateway](../technologies/azure-api-management-ai-gateway.md) • [Observability](../technologies/azure-monitor-opentelemetry-observability.md) • [Private ACR](../technologies/private-acr-container-supply-chain.md)

## Hardening interpretation (2026-11-24)

This sequence describes POC behavior and intended extensions. Recorded timings are individual observations, not service-level guarantees. Mandatory rules must precede any optional classifier; malformed output, exhausted budgets or privacy-check failure use the [application failure matrix](../application-architecture.md#6-fail-safe-degradation-and-execution-controls). A missing critical startup credential fails configuration; only a configured, usable deterministic service may remain healthy during an optional-model outage. See [contracts-v0](../contracts-v0.md#7-bounded-request-and-execution-profile) for A2A bounds and skill approvals.
