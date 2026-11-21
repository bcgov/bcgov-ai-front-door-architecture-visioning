# Runtime Pattern: MAF 1.0 V2 Specialist Workflow Sequence

> **Editable Mermaid source:** [diagrams/maf-specialist-workflow-sequence.mmd](../../diagrams/maf-specialist-workflow-sequence.mmd)
>
> **Companion deployment view:** [ACA Plan B + MAF 1.0 ALZ Deployment](aca-maf-plan-b-deployment.md)
>
> **Reference implementation:** `small-claims-agent-app` V2 (`WP-01B`, `JAG-CSO-Assistant` `feat/small-claims-v2-maf`).

## 1. End-to-End Turn Sequence (`WorkflowBuilder` + `TurnGate` + Deterministic Boundary)

```mermaid
sequenceDiagram
    autonumber

    actor U as Citizen / Caller<br/>(React UI or Front Door A2A)

    box rgb(235, 245, 251) Layer 3: hosts/ (ACA FastAPI or Foundry PORT=8088)
        participant Host as FastAPI Host / A2A Host<br/>(POST /api/chat, /api/render)
    end

    box rgb(234, 250, 241) Layer 1: core/ (MAF 1.0 — Zero Host Imports)
        participant Gate as TurnGateExecutor<br/>(RuleTurnGate / Future Decision 1.1)
        participant Agent as ClarifyAgentExecutor<br/>(MAF 1.0 Agent + Middleware)
        participant Skills as SkillsProvider<br/>(FileSkillsSource: AGENT.md / SKILL.md)
    end

    box rgb(245, 238, 248) Layer 2: clients/ & External Services
        participant Client as OpenAIChatCompletionClient<br/>(429 Backoff, enable_sensitive_data=False)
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
    else AI_ENABLED = true (MAF 1.0 WorkflowBuilder Graph)
        Host->>Gate: Run SmallClaimsWorkflowRunner(request)

        rect rgb(246, 252, 248)
            Note over Gate: 2. Hybrid Turn Gating (0 LLM Hops when deterministic)
            Gate->>Gate: Classify turn (RuleTurnGate today,<br/>Decision 1.1 /systemone drop-in after WP-01A)
        end

        alt Deterministic Rule / Limit / Legal-Advice / Human Escalation
            Gate-->>Host: Short-circuit deterministic reply (e.g., $5k CRT / $35k limit, no legal advice, human handoff)
            Host->>OTel: Emit span (route=deterministic, llm_calls=0, no bodies)
            Host-->>U: ChatResponse(reply=..., ai=True)
        else LLM Clarification Needed
            Gate->>Agent: Dispatch to ClarifyAgentExecutor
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
                    Agent-->>Host: Bounded reply (<= 3 short sentences, no filing claim)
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

    rect rgb(254, 253, 245)
        Note right of U: 4. Deterministic Action Boundary (Never Invoked by LLM)
        U->>Host: POST /api/render (canonical case JSON)
        Host->>PDF: validate_ready_for_pdf() + render_pdf_package()
        PDF-->>Host: notice-of-claim-package.pdf
        Host-->>U: 200 OK (application/pdf)
    end
```

## 2. Key Architectural Properties Shown

- **Zero-LLM-Hop Fast Path:** `TurnGateExecutor` (`RuleTurnGate` today; **Microsoft Decision 1.1** `/providers/microsoft/v1/systemone` drop-in once `WP-01A` clears) short-circuits statutory thresholds (`$5,000` CRT / `$35,000` Small Claims), legal-advice boundaries, and human escalations without invoking a generative LLM.
- **Native Progressive Disclosure:** `SkillsProvider(FileSkillsSource(...))` loads `AGENT.md` and `SKILL.md` into the MAF 1.0 `Agent` context (swappable to a Key Vault Signed-Blob provider in `WP-03`).
- **Graceful Degradation & Health Safety:** Any Hub timeout or exhausted HTTP 429 retry raises `AssistantUnavailable` and falls back cleanly to scripted help (`ai: False`) while keeping `GET /bcgovhealthcheck` at HTTP `200`.
- **PII-Free Observability:** MAF OpenTelemetry runs with `enable_sensitive_data=False` so Azure Monitor receives latency, route, and token metadata only—never citizen prompts or replies.
- **Strict Deterministic Action Boundary:** Document validation and PDF generation (`POST /api/render`) remain outside the LLM path entirely.
