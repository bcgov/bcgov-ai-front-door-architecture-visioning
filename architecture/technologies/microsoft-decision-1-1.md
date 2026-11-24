# Technology Profile: Microsoft Decision 1.1 (System One Classifier)

> **Role:** Specialized, low-latency **decision-scoring model** (GA, Microsoft Ignite November 2026) that serves as **MAF's intelligent switchboard before generation** and **output evaluator after generation**—returning typed, calibrated probabilities rather than generated prose.
>
> **Deep-Dive Evidence:** [research/microsoft-decision-1-1-routing.md](../../research/microsoft-decision-1-1-routing.md) • **Pattern:** [Know → Decide → Reason](../patterns/know-decide-reason-pattern.md)

## 1. Key Capabilities & API Contract

- **Dedicated System One API (not OpenAI Chat/Responses):** Invoked at `POST https://<foundry-resource-endpoint>/providers/microsoft/v1/systemone` with a shared `state` and a dictionary of typed `questions` evaluated together in a single round-trip:
  - `noul` — binary probability (`0.0–1.0`)
  - `choice` — multi-class selection + probability per option (including explicit `"Cannot determine"`)
  - `score` — ordered rubric rating
- **Performance & FinOps:** ~**123 ms** median latency (>2× faster than Decision 1.0), ~32K context window, multimodal (text, JSON, up to 8 images), ~$0.042–$0.046 per 1M input tokens, and **$0 per 1M output tokens**.

## 2. Three Roles in the BC.Gov AI Front Door

1. **Front Door Federated Capability Routing:** Ranks Top-5–8 Level-1 manifests returned by Azure AI Search (e.g., `Residential Tenancy: 0.76`, `Small Claims: 0.19`, `Cannot determine: 0.05`) so high-confidence turns route at **0–1 generative LLM hops** (`ADR-014`).
2. **Pre-Generation Specialist Turn Gating:** Sits after deterministic `step-rules.json` validation (`StepValidatorExecutor`) and before the generative MAF agent to classify bounded natural-language variations (e.g., *"I'm filing for Acme Landscaping Ltd."* → `Organization: 0.98`) and policy/escalation boundaries without invoking a frontier LLM.
3. **Post-Generation Output Evaluation:** Grades a generative agent's draft reply against supplied criteria before returning it to the citizen (procedural info vs. legal advice, groundedness against references, consistency with deterministic rules, absence of unsupported promises).

## 3. Non-Negotiable Guardrails & `WP-01A` Blockers

- **Structured ≠ Deterministic:** Decision 1.1 is still a **probabilistic model**. Never use it for exact arithmetic/regexes/statutory limits that Python/JSON can prove conclusively, and never use it as a security/trust-zone boundary. Enforce calibrated confidence bands (`high` → route, `medium` → clarify, `low` / `"Cannot determine"` → abstain/escalate).
- **BC Gov AI Services Hub Blockers (`WP-01A`):**
  1. Hub APIM must explicitly expose `/providers/microsoft/v1/systemone` over `privatelink`.
  2. Hub APIM must apply a protocol-aware minimization/redaction policy for the System One payload; do not bypass privacy checks merely because the existing policy expects OpenAI `messages`.
  3. Confirm an approved **Canadian-geography deployment** and privacy/retention settings before sending real citizen text; FOIPPA section 30.1 is repealed (see the business view).

## Related Profiles

[MAF 1.0](microsoft-agent-framework.md) • [BC Gov AI Services Hub](bc-gov-ai-services-hub.md) (Decision 1.1 is not yet routable through the tenant gateway) • [APIM AI Gateway](azure-api-management-ai-gateway.md)
