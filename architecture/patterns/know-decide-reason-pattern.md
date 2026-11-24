# Architecture Pattern: Know → Decide → Reason (Deterministic-First Hybrid AI)

> **Guiding Philosophy:** **Deterministic by default. Decision intelligence when you must choose. Generative intelligence when you must reason or communicate.** — orchestrated together by **Microsoft Agent Framework (MAF 1.0)** without forcing every citizen turn through a generative LLM.
>
> **Related Artifacts:**
> - [MAF 1.0 V2 Specialist Workflow Sequence](maf-specialist-workflow-sequence.md)
> - [ACA Plan B + MAF 1.0 ALZ Deployment](aca-maf-plan-b-deployment.md)
> - [Microsoft Decision 1.1 Routing & Hybrid Gating Research](../../research/microsoft-decision-1-1-routing.md)
> - [Architecture Principles (Principle 6)](../../06-architecture-principles.md)

---

## 1. Three Kinds of Computation

MAF 1.0 acts as the orchestration fabric joining three distinct computational layers—each used strictly for what it is best at:

```mermaid
flowchart TB
    User["<b>Citizen / External AI Agent</b>"]
    subgraph MAF["MAF 1.0 WorkflowBuilder Orchestration Fabric"]
        Det["<b>1. KNOW — Deterministic Software (Python / JSON)</b><br/>Schema validation, regexes (postal/phone/name), allowed choices,<br/>unambiguous aliases, statutory limits ($5k CRT / $35k), reviewed FAQs<br/><i>0 LLM calls • &lt;50ms • Auditable • Zero hallucination</i>"]
        DecPre["<b>2. DECIDE (Pre-Generation) — Decision Intelligence (Decision 1.1)</b><br/>Bounded judgment: classify turn, rank capabilities, select tool/route,<br/>gate policy/escalation with calibrated probabilities + 'Cannot determine'<br/><i>~123ms • $0 output tokens • Probabilistic (never treated as deterministic)</i>"]
        Gen["<b>3. REASON — Generative Intelligence (MAF Agent + Frontier LLM)</b><br/>Explain nuance, synthesize grounded guidance from SKILL.md + references,<br/>converse on genuinely ambiguous or multi-factor situations<br/><i>1 LLM call • Constrained by active step valid choices</i>"]
        DecPost["<b>4. EVALUATE (Post-Generation) — Decision Intelligence (Decision 1.1)</b><br/>Verify procedural info vs. legal advice, groundedness against references,<br/>no contradiction with deterministic rules, no unsupported promises<br/><i>Typed pass/escalate probabilities before returning to citizen</i>"]
    end
    Resp["<b>Response + Structured Provenance</b><br/>(source, rule/skill, rule_version, llm_calls)"]

    User --> Det
    Det -- "Known / Validated / Reviewed FAQ (0 LLM)" --> Resp
    Det -- "Unresolved natural-language judgment" --> DecPre
    DecPre -- "High confidence bounded route / escalation" --> Resp
    DecPre -- "Needs reasoning / language (or medium/low confidence)" --> Gen
    Gen --> DecPost
    DecPost -- "Pass (grounded & policy-safe)" --> Resp
    DecPost -- "Boundary violation / low groundedness → Clarify or Escalate" --> Resp

    classDef det fill:#EAFAF1,stroke:#28B463,stroke-width:1.5px,color:#145A32
    classDef dec fill:#FEF9E7,stroke:#D4AC0D,stroke-width:1.5px,color:#7D6608
    classDef gen fill:#F5EEF8,stroke:#8E44AD,stroke-width:1.5px,color:#4A235A
    classDef io fill:#EBF5FB,stroke:#2E86C1,stroke-width:1.5px,color:#1B4F72

    class Det det
    class DecPre,DecPost dec
    class Gen gen
    class User,Resp io
```

| Computation Layer | Nature | Concrete Justice / Front Door Examples | Role |
|---|---|---|---|
| **1. Know (`Python` / `step-rules.json`)** | **Deterministic** | `$45,000 > $35,000`; postal code `V8W 1N6` vs. `90210`; `"company"` → `Organization`; required fields; reviewed FAQs | Decide conclusively with **0 LLM calls** |
| **2. Decide (`Microsoft Decision 1.1`)** | **Probabilistic decision** | *"I'm filing for Acme Landscaping Ltd."* → `Organization (0.98)`; Front Door ranking (`Residential Tenancy 0.76`, `Small Claims 0.19`); pre-generation turn-type gating; **post-generation output evaluation** | Act as MAF's intelligent switchboard & output grader without generating prose |
| **3. Reason (`MAF Agent` + `GPT-5.6`)** | **Probabilistic generation** | *"I operated under a business name when the contract was signed, then incorporated and was paid personally — who brings the claim?"* | Reason, explain nuance, and communicate conversationally |

---

## 2. Non-Negotiable Caveat: Structured ≠ Deterministic

Never treat **Decision 1.1** as deterministic simply because its output is structured JSON with typed probabilities. It remains a **probabilistic model** and must obey calibrated confidence bands plus explicit abstention (`"Cannot determine"`):

| Confidence Band | Action |
|---|---|
| **High confidence** (e.g., $P_1 \ge 0.95$ with clear margin $\Delta$) | Take the permitted deterministic route or load the selected specialist skill. |
| **Medium confidence** | Ask the citizen a focused clarifying question with explicit choices. |
| **Low / ambiguous confidence** (or `"Cannot determine"` wins) | Abstain from automatic routing → escalate to generative reasoning or a human service route. |

*(Trust Zone 1 / 2 / 3 authorization, Entra Agent ID `oid` checks, and APIM `/mcp` CRL enforcement remain strictly outside both Decision 1.1 and generative LLMs.)*

---

## 3. Four-Layer Escalation Ladder (Scaling to 400–500 Government Forms)

To scale across hundreds of government forms and services without turning every interaction into a frontier-LLM call:

1. **Layer 1 — Schema (0 LLM calls):** Required fields, dates, currency, integers, Canadian postal codes, NANP phone numbers, email format, max length, allowed enum values.
2. **Layer 2 — Business Rules (0 LLM calls):** Statutory limits (`$35,000` Small Claims, `$5,000` CRT), valid court registries, allowed claimant types, conditional step transitions.
3. **Layer 3 — Known Explanations / Reviewed FAQs (0 LLM calls):** SME-approved plain-language answers to recurring citizen questions (e.g., *"Why do you need my address?"*).
4. **Layer 4 — Genuine Ambiguity (Decision 1.1 → MAF Agent):** Unstructured edge cases requiring bounded judgment or grounded conversational reasoning.

---

## 4. Executable Capability Packages & Operational Provenance

Under Progressive Disclosure (`ADR-003`) and Key Vault Signed Skill Bundles (`ADR-012`), a domain skill is no longer just a prompt—it is a **versioned, signed executable unit of dual knowledge**:

```text
notice-of-claim-intake/
├── SKILL.md                  # Generative instructions & boundaries
├── assets/
│   └── step-rules.json       # Machine-deterministic rules (choices, aliases, regexes, FAQs)
└── references/
    ├── jurisdiction.md       # Authoritative policy & procedural references
    └── claimant-types.md
```

- **Two-Sided Decision 1.1 Sandwich:**
  - *Before generation:* Decision 1.1 ranks **already authorized choices** (capability routing, tool selection, escalation signals); deterministic policy decides what may execute.
  - *After generation:* Decision 1.1 evaluates **what the agent did** (procedural information vs. legal advice, groundedness against supplied references, consistency with `step-rules.json`, absence of unsupported promises).
- **Traceable Government Provenance:** Responses can emit structured metadata without logging citizen PII (`enable_sensitive_data=False`):

```json
{
  "source": "validator",
  "rule": "small_claims_limit",
  "rule_version": "2026.11",
  "llm_calls": 0
}
```
versus:
```json
{
  "source": "agent",
  "skill": "notice-of-claim-intake",
  "llm_calls": 1
}
```
