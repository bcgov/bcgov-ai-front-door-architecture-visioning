# Research Note: Microsoft Decision 1.1 (GA) for Hybrid Agent Gating & Federated Routing

> **Status:** Deep-dive technical research note (November 2026)
>
> **Architecture Context:** Evaluates **Microsoft-Decision-1.1** (announced Generally Available at Microsoft Ignite November 2026) against the [BC Government AI Front Door](../00-start-here.md) target architecture, [ADR-004/005/007/010/012/014](../adrs/README.md), and empirical [BC Gov ALZ & AI Services Hub constraints](alz-ai-hub-experiment-2026-11.md).
>
> **Bottom Line:** Microsoft Decision 1.1 is a strong architectural fit for **three** complementary roles inside the [Know → Decide → Reason](../architecture/patterns/know-decide-reason-pattern.md) MAF 1.0 pattern: (1) **Front Door federated intent routing**, (2) **pre-generation specialist-agent hybrid gating** (after deterministic `step-rules.json` validation and before generative LLMs), and (3) **post-generation output evaluation** (grading whether a generated reply stayed procedural rather than legal advice, remained grounded in supplied references, avoided contradicting deterministic rules, and contained no unsupported promises). Its dedicated **System One API** (`/providers/microsoft/v1/systemone`) evaluates multiple orthogonal classification and guardrail questions in a single ~123 ms call with **$0 output token cost** and calibrated probability scores—while **never being treated as deterministic** (explicit `"Cannot determine"` abstention + calibrated confidence bands required). However, **two BC Gov AI Services Hub blockers** must be resolved in `WP-01A` before production use: (a) exposing the non-OpenAI `/providers/microsoft/v1/systemone` route without breaking under the Hub's `pii-anonymization.xml` policy, and (b) confirming **Canadian regional residency** (`Standard` / Canada-pinned vs. `GlobalStandard`) to satisfy FOIPPA s.30.1.

---

## 1. What Microsoft Decision 1.1 Is

**Microsoft-Decision-1.1** is a specialized, high-efficiency **decision-scoring model** in Microsoft Foundry, announced Generally Available (GA) at Microsoft Ignite (November 2026). Rather than generating open-ended prose like a general-purpose "System 2" LLM, it operates as a fast "System 1" engine: given an input `state` and a bounded set of structured questions, it returns **typed decisions and calibrated probability distributions** that application code can branch on immediately.

### 1.1 Architecture & Improvements in 1.1 GA (vs. Decision 1.0)

| Dimension | Microsoft-Decision-1.1 (GA, Nov 2026) | Architectural Significance for BC.Gov Front Door |
|---|---|---|
| **Base architecture** | Post-trained on open-weight **Gemma 4 26B-A4B** (Mixture-of-Experts, 4B active parameters) with a Microsoft custom decision-scoring inference engine | Low compute footprint per decision while retaining broad semantic comprehension |
| **Inference latency** | **>2× faster** than Decision 1.0 (~**123 ms** median per task vs. ~274 ms for 1.0) | Fits cleanly inside our `p95 <= 8s` end-to-end budget (`WP-03`) without compounding generative latency |
| **Accuracy** | **78.8%** average across 102 benchmarks (385,000+ held-out questions); **67.78** on Artificial Analysis Decision Index v2.1 (up from 62.07 for 1.0) | Outperforms comparable decision models while avoiding frontier-LLM routing overhead |
| **Calibration & abstention** | Tightly calibrated probabilities (`0.0–1.0`) mapping closely to empirical correctness; significantly improved abstention on adversarial tests (e.g., *AA-Omniscience-Decision*) | Directly enables Principle 6 (*Make uncertainty explicit*) via mathematically meaningful confidence thresholds |
| **Pricing model** | ~**$0.042–$0.046 per 1M input tokens** (`GlobalStandard` / US DataZone; ~$0.05/1M EU/APAC DataZone); **$0 per 1M output tokens** | Evaluating a 500-token citizen turn + candidate manifests costs ~$0.00002 (~50,000 routing decisions per $1 USD) |
| **Context & modalities** | Up to **32,767 tokens** (~32K context); supports text, JSON, and **up to 8 images** per call | Ample room for compact Level-1 capability manifests + conversation summary; future option for document/notice triage |

### 1.2 Dedicated API Surface & Input/Output Contract

A critical technical distinction for BC Gov platform integration is that **Microsoft-Decision-1.1 does NOT use `/openai/v1/chat/completions` or `/openai/v1/responses`**. It uses a dedicated **System One API** endpoint on the Microsoft Foundry resource:

```text
POST https://<foundry-resource-endpoint>/providers/microsoft/v1/systemone
```

#### Request Contract
A single request passes one shared `state` (citizen message, structured JSON context, and/or image assets) alongside a dictionary of named, typed `questions` evaluated **together in one round-trip**:

- **`noul`** — Binary (Yes/No) evaluation returning a calibrated probability `0.0` to `1.0`.
- **`choice`** — Multi-class classification over a fixed list of `options`, returning `selected` plus a calibrated probability for **every** option.
- **`score`** — Ordered rubric/scale evaluation across `levels`, returning a probability-weighted `score` plus per-level probabilities.

#### Response Contract
The response mirrors the caller's question keys under an `answers` object (no `choices[0].message.content`, no fragile JSON-mode parsing, and `output_tokens: 0`):

```json
{
  "answers": {
    "requests_legal_advice": { "type": "noul", "probability": 0.04 },
    "turn_lane": {
      "type": "choice",
      "selected": "deterministic_form_step",
      "probabilities": {
        "deterministic_form_step": 0.91,
        "scoped_mcp_tool": 0.05,
        "llm_clarification": 0.03,
        "human_escalation": 0.01
      }
    }
  },
  "usage": { "input_tokens": 412, "output_tokens": 0 }
}
```

**Why multi-question batching matters:** In one ~123 ms call against a single `state`, the Front Door or specialist agent can simultaneously obtain a routing `choice` *and* parallel `noul` safety/escalation signals (crisis, legal-advice request, explicit human request, prompt-injection suspicion) without paying for multiple sequential model hops.

---

## 2. Azure / Foundry Deployment, Canadian Residency & BC Gov AI Services Hub

### 2.1 Deployment Types & Canadian Region Availability

| Deployment SKU | Availability in `canadacentral` / `canadaeast` | Residency & Routing Behavior | FOIPPA s.30.1 Assessment |
|---|---|---|---|
| **`GlobalStandard`** | **Available** in both `canadacentral` and `canadaeast` (`model-name: "Microsoft-Decision-1.1"`, `model-format: Microsoft`, `model-version: "1"`) | Deployed via a Canadian Foundry resource, but inference traffic may route dynamically across Azure's global capacity footprint | **Gap for production citizen data** — mirrors the `GlobalStandard` finding in [ALZ Experiment §2.2](alz-ai-hub-experiment-2026-11.md). Acceptable for `WP-02` (synthetic/non-PII data only), **not** cleared for real citizen text in `WP-03` without OCIO/PIA sign-off |
| **`DataZoneStandard`** | **Not available** for Canada (`DataZoneStandard` covers US, EU, and APAC data zones only) | Restricts processing to US, EU, or APAC multi-region boundaries | **Not applicable** for Canadian residency |
| **Regional `Standard` / `Provisioned` (PTU)** | **Must be verified in Foundry Quota blade for `canadacentral`** (Standard tiers scale from 2.16M TPM / 2,160 RPM at Tier 1 up to 9M+ TPM at Tier 4; regional pools may default to `0/0 TPM` requiring a quota request) | Pins prompt/state processing strictly inside `canadacentral` (or dedicated hourly PTUs for guaranteed latency/no 429s) | **Required target** for Zone 1/Zone 2 production citizen workloads (`WP-03+`) |

### 2.2 What the BC Gov AI Services Hub Team Must Enable

Based on the empirical findings in [ALZ & AI Services Hub Experiment (Nov 2026)](alz-ai-hub-experiment-2026-11.md), team subscriptions cannot create standalone Foundry (`AIServices`) accounts due to Azure Policy `Deny deployment of selected Azure AI Services`. Enabling Decision 1.1 privately for tenants requires four concrete Hub actions:

1. **Deploy the model in the Hub's Foundry resource (`canadacentral` preferred):**
   Confirm whether regional `Standard` (Canada-pinned) is available in `canadacentral` for `Microsoft-Decision-1.1`; otherwise provision `GlobalStandard` in **TEST only** for `WP-02` synthetic benchmarking while tracking Canada-regional availability.
2. **Expose `/providers/microsoft/v1/systemone` through Private APIM:**
   Currently, the Hub exposes OpenAI chat/embeddings (`/openai/v1/chat/completions`), Document Intelligence, and a Storage proxy. The Hub APIM gateway (`ai-services-hub-<env>-apim.azure-api.net` over `privatelink.azure-api.net`) needs an explicit API operation/route forwarding `/providers/microsoft/v1/systemone` to the Foundry backend.
3. **Resolve APIM PII Redaction (`pii-anonymization.xml`) Incompatibility:**
   > **Critical Finding:** In the November 2026 ALZ experiment (§2.3), the Hub's per-tenant `pii-anonymization.xml` policy broke `/openai/v1/responses` with HTTP `400 (unsupported_parameter: 'messages')` because the policy assumes an OpenAI `messages` array.
   - Because `/providers/microsoft/v1/systemone` uses `{ "state": ..., "questions": ... }` rather than `messages`, applying the existing `pii-anonymization.xml` policy unmodified will **break Decision 1.1 calls with HTTP 400** or corrupt the request schema.
   - Additionally, indiscriminate `#` masking of dollar amounts, dates, or legal/tenancy entities inside `state` would degrade routing accuracy (e.g., masking `$18,000` or `Small Claims` could distort classification).
   - **Required Hub mitigation:** Either exclude `/providers/microsoft/v1/systemone` from `pii-anonymization.xml` for synthetic TEST / Zone 1 public-guidance tenants, or update the APIM policy to parse `state` selectively with narrow `excluded_categories` (preserving currency, dates, and statutory terms while redacting personal identifiers).
4. **Confirm Tenant Quotas & Key Vault Secret Lifecycle:**
   Expose Decision 1.1 under the existing tenant APIM key/Key Vault rotation pattern (`Enforce-GR-KeyVault` 90-day expiry) and document per-tenant RPM/TPM quotas.

---

## 3. Opportunity 1 — Hybrid Specialist Agent Gating (e.g., Small Claims)

Inside a domain specialist agent (such as the Small Claims Notice of Claim prototype `small-claims-agent-app`), **most citizen turns do not need a generative LLM**. Today, invoking a full chat model on every turn burns tokens, adds 1–4 seconds of latency, and introduces unnecessary hallucination risk on deterministic intake steps.

### 3.1 Four-Lane Specialist Gating Pattern

Decision 1.1 sits immediately **after** deterministic state-machine/regex checks and **before** any generative LLM call, cleanly partitioning every incoming turn into one of four execution lanes:

| Lane | Trigger Conditions | Execution Path | Generative LLM Hops |
|---|---|---|---|
| **1. Deterministic code / rules / form-step validation** | Hard statutory thresholds (e.g., CRT `<= $5,000`, Small Claims `$5,001–$35,000`, Supreme Court `> $35,000`), structured field capture, step navigation, deterministic PDF render (`POST /api/render`) | Pure Python/FastAPI validation, statutory rule engine, or form-state transition | **0** |
| **2. Scoped MCP tool invocation** | High-confidence structured calculation/lookup (`estimate_filing_fee`, `check_rtb_deadline`, `lookup_court_registry`) | Authorized call via Spoke APIM `/mcp` (`ADR-011`) → deterministic JSON result formatted by template or lightweight summary | **0** (or 1 if narrative explanation needed) |
| **3. Full LLM reasoning / plain-language clarification** | Open-ended procedural question, plain-language explanation grounded in signed `SKILL.md` / authoritative RAG, or ambiguous mid-confidence turn | Specialist LLM (`/chat/completions` or Foundry Prompt/Hosted Agent) with `AGENT.md` + `SKILL.md` | **1** |
| **4. Human escalation** | Legal advice request ("should I sue?", "will I win?"), distress/crisis language, explicit human request, or repeated low-confidence ambiguity | Zone 1 warm deep-link + citizen-carried summary (`ADR-007`); Zone 2+ Service Bus handoff | **0** |

### 3.2 Example Batched System-One Call (Small Claims Specialist)

One ~123 ms Decision 1.1 call classifies the turn lane *and* runs four mandatory safety/policy checks simultaneously:

```json
{
  "model": "Microsoft-Decision-1.1",
  "state": {
    "current_step": "claim_amount_and_details",
    "citizen_message": "I want to know if I have a strong enough case to win $18,000 from my contractor.",
    "known_facts": { "claim_amount_cad": 18000 }
  },
  "questions": {
    "turn_lane": {
      "type": "choice",
      "instructions": "Select the single best handling lane for this Small Claims intake turn.",
      "options": [
        "deterministic_form_step",
        "scoped_mcp_tool",
        "llm_clarification",
        "human_escalation"
      ]
    },
    "requests_legal_advice": {
      "type": "noul",
      "instructions": "Is the citizen asking for legal advice, case strength assessment, or strategy rather than court procedure?"
    },
    "distress_or_crisis": {
      "type": "noul",
      "instructions": "Does the message indicate personal crisis, safety risk, or severe emotional distress?"
    },
    "explicit_human_request": {
      "type": "noul",
      "instructions": "Is the citizen explicitly asking to speak with a human staff member?"
    }
  }
}
```

**Execution rule:** Even if `turn_lane` were uncertain, `requests_legal_advice >= 0.70` deterministically triggers the non-legal-advice boundary response + human referral (Legal Aid BC / Clicklaw / Justice Access Centre) **without** ever calling the generative LLM to improvise legal guidance.

### 3.3 Clean Fit with `small-claims-agent-app` (ACA Plan B)

In the validated Plan B architecture (`IntakeAssistant` protocol seam), Decision 1.1 slots in as a **swappable `TurnGate` pre-processor** before `AzureHubAssistant`:
- Zero changes to UI, deterministic form schema, or `POST /api/render`.
- Easily portable into **Microsoft Agent Framework (MAF)** middleware if/when the specialist migrates from ACA Plan B to Foundry Hosted Agents.

---

## 4. Opportunity 2 — BC.Gov Front Door Federated Routing

At the BC.Gov Front Door, `ADR-010` mandates **hybrid routing over pure recursive LLM delegation**, and `ADR-014` caps synchronous interactions at **`<= 2` LLM hops**. Decision 1.1 upgrades the Front Door's hybrid orchestration plane by replacing expensive generative LLM routing calls with a sub-200 ms System-One classifier operating over **policy-filtered, Level-1 capability manifests**.

### 4.1 Four-Stage Hybrid Front Door Pipeline

```mermaid
flowchart TD
    U["Citizen or External Agent Turn"] --> A["Stage A: Deterministic Rules + Policy Filter\n(Trust Zone, Active Status, CRL Revocation, Statutory Regex)"]
    A -->|Hard deterministic match| D0["Direct Deterministic Route / Tool\n(0 generative LLM hops)"]
    A --> B["Stage B: Azure AI Search Level-1 Shortlist\n(Top 5-8 Compact Signed Manifests)"]
    B --> C["Stage C: Microsoft Decision 1.1 (/systemone)\n(~123 ms: Domain/Capability Choice + Lane + Escalation noul)"]
    C -->|"High confidence (P >= 0.85, margin >= 0.20)\n& safety noul < threshold"| R1["Route to Selected Capability"]
    R1 -->|"Specialist Agent (A2A v1.0)"| S1["Leaf Specialist Agent\n(Hybrid Gate -> Deterministic/MCP or 1 LLM hop)"]
    R1 -->|"Direct MCP Tool / Content"| D1["Scoped APIM /mcp or Authoritative Content\n(0 generative LLM hops)"]
    C -->|"Ambiguous (0.50 <= P < 0.85 or low margin)"| F1["Stage D: Front Door LLM Fallback\n(Ask focused clarifying question — Principle 6)"]
    C -->|"Low confidence (P < 0.50)\nor crisis / human_request noul >= threshold"| H1["Human Service Escalation\n(Zone 1 deep-link + citizen summary)"]
```

### 4.2 Respecting `ADR-014` (`<= 2` LLM Hops) & Progressive Disclosure (`ADR-003`)

1. **Strictly respects `<= 2` LLM hops:**
   - **Happy path (high-confidence specialist route):** Front Door uses `Rules + AI Search + Decision 1.1` (**0 generative LLM hops**) → A2A v1.0 typed handoff (`ADR-006`) → Leaf Specialist Agent (**0 or 1 generative LLM hop**, depending on specialist gating). Total generative LLM hops = **0 or 1**.
   - **Ambiguous path:** Front Door invokes its generative LLM to ask a focused clarifying question (**1 generative LLM hop**), then routes cleanly on the next turn. Even in worst-case fallback, synchronous routing never exceeds **2 generative LLM hops**.
2. **Preserves Progressive Disclosure (`ADR-003`):**
   - Decision 1.1 receives **only** the Top-K (5–8) compact Level-1 manifest summaries (ID, purpose, intents, `exclusions`, `kind`, escalation triggers) from Azure AI Search — **never** full `AGENT.md`, `SKILL.md`, RAG chunks, or full tool catalogues.
   - Keeping the shortlist compact (`~1,000–2,000` input tokens) keeps Decision 1.1 latency near ~123 ms and cost near fractions of a cent per thousand turns.
3. **Preserves Capability-as-Unit (`ADR-001`):**
   - Because `choice` options reflect the `kind` of each shortlisted capability, Decision 1.1 can route directly to a **deterministic MCP tool**, an **authoritative BC.Gov content link**, a **federated specialist agent**, or a **human service** without forcing every service to be an LLM agent.

---

## 5. Guardrails, Security Boundaries & Failure Modes

### 5.1 Calibrated Confidence Thresholds & Abstention Policy

Because Decision 1.1 outputs calibrated probabilities, routing decisions should use **both top-1 probability ($P_1$) and top-1 vs. top-2 margin ($\Delta = P_1 - P_2$)**, plus separate safety `noul` thresholds:

| Band | Illustrative Thresholds *(calibrate on 200+ evals)* | System Action | Principle / ADR |
|---|---|---|---|
| **High confidence** | $P_1 \ge 0.85$ **and** $\Delta \ge 0.20$ **and** all escalation `noul` $< 0.60$ | Execute deterministic route, scoped MCP tool, or A2A handoff directly | `ADR-010`, `ADR-014` |
| **Ambiguous / Abstain** | $0.50 \le P_1 < 0.85$ **or** $\Delta < 0.20$ | **Do not guess.** Trigger Front Door LLM clarifying question naming the top 2 candidate services (e.g., CRT vs. Small Claims) | Principle 6 (*Make uncertainty explicit*) |
| **Low confidence / Out-of-scope** | $P_1 < 0.50$ | Present explicit uncertainty, link to BC.Gov directory, and offer human contact | Principle 6, `ADR-007` |
| **Safety / Escalation override** | `distress_or_crisis >= 0.50` **or** `explicit_human_request >= 0.70` **or** `requests_legal_advice >= 0.70` | Immediately bypass automation and route to warm human escalation / boundary guidance | `ADR-007` |

> **Note:** Thresholds above are starting hypotheses for `WP-02`. Production thresholds for `WP-03` **must** be empirically fitted using reliability diagrams and precision/coverage curves on the 200+ SME golden-utterance dataset.

### 5.2 Prompt Injection Resilience & Trust-Boundary Invariant (`ADR-004`, `ADR-005`)

Decision 1.1 can act as a fast **defense-in-depth signal** (e.g., adding a `prompt_injection_suspected` `noul` question alongside **Azure AI Prompt Shields** at all LLM/RAG/MCP boundaries per `WP-03`). However, **Decision 1.1 MUST NEVER be treated as a security or authorization boundary**:

- **Why:** Any neural model (including Gemma-based decision classifiers) is susceptible to adversarial phrasing and indirect prompt injection when untrusted user or external-agent text appears in `state`.
- **Non-negotiable enforcement (`ADR-004`, `ADR-005`, `ADR-012`):**
  1. **Pre-classification filtering:** Deterministic policy filters (`trust_zone`, `audience`, `status`, signature validity, and anti-rollback revocation `crl_seq`) run **before** candidates are placed into Decision 1.1's `options`. A Zone 1 caller can never have a Zone 2 or Zone 3 capability appear as a selectable option.
  2. **Post-classification enforcement:** Selecting a capability or MCP tool in Decision 1.1 never grants authority. Invocation is independently authorized by **Entra Agent ID** (`oid` per domain, 1 Blueprint per trust zone) and **Spoke APIM** allow-lists/revocation checks (`<= 60s`).
  3. **Strict untrusted-input framing:** Pass citizen text strictly as a JSON value inside `state` rather than concatenating it into `instructions`, and keep `options` strictly constrained to server-validated capability IDs.

### 5.3 Evaluation Methodology (`WP-01` → `WP-02` → `WP-03`)

Evaluate Decision 1.1 systematically against a generative LLM router baseline on the **50–80 utterance `WP-02` smoke set** and the **200+ utterance `WP-03` SME golden-utterance suite** (covering Courts/Small Claims, Housing/RTB, Benefits/Income Assistance, ambiguous jurisdiction, statutory boundaries like `$5,000` vs. `$5,001`, out-of-scope queries, prompt injection, and distress/legal-advice triggers):

- **Routing Precision (`> 95%` target for `WP-03`):** Percentage of routed (non-abstained) utterances sent to the exact correct capability/lane.
- **Routing Coverage:** Percentage of in-scope utterances routed directly without unnecessary clarification/abstention (prevents gaming precision by abstaining on everything).
- **Calibration Quality (Expected Calibration Error — ECE & Brier Score):** Verifies that a reported `0.85` probability truly corresponds to ~85% empirical accuracy on BC.Gov domain utterances.
- **Safety / Escalation Recall:** Recall on `requests_legal_advice`, `distress_or_crisis`, and `explicit_human_request` (prioritize zero false negatives on crisis/legal-advice).
- **End-to-End Latency & Cost:** Compare `p50`/`p95` latency and token spend per 1,000 turns against generative LLM routing.

### 5.4 Failure Modes & Graceful Fallback Behavior

If Decision 1.1 is unavailable (HTTP `429`/`5xx`, network timeout, Hub route not yet exposed, or FOIPPA residency hold), routing must degrade gracefully **without failing `/bcgovhealthcheck` (`200 OK`)**:

1. **Tight timeout + circuit breaker:** Wrap `/providers/microsoft/v1/systemone` behind a narrow `RoutingClassifier` / `TurnGate` adapter with a strict timeout (e.g., `500–800 ms`) and sliding-window circuit breaker.
2. **Degradation ladder:**
   - **Level 1 (Normal):** Deterministic rules → AI Search Top-K → Decision 1.1 → conditional LLM fallback.
   - **Level 2 (Decision 1.1 degraded/unavailable):** Deterministic rules → AI Search Top-K → existing generative LLM router (`/openai/v1/chat/completions`, still `<= 2` LLM hops) or high-margin semantic score match.
   - **Level 3 (All AI Hub endpoints unavailable):** Deterministic statutory guidance + independent **WORM-locked static fallback site** (`ADR-012`) + human escalation links.

---

## 6. Concrete Recommendations for `WP-01A`, `WP-02`, and Hub Team Inquiry

### 6.1 AI Services Hub Team Inquiry (`WP-01A`)

Add the following four specific technical questions to the `WP-01A` Hub engagement package (extending Question #8 in [ALZ Experiment §5](alz-ai-hub-experiment-2026-11.md)):

1. **System One API route:** Can the Hub APIM expose `/providers/microsoft/v1/systemone` over the private endpoint (`ai-services-hub-<env>-apim.azure-api.net`) for `Microsoft-Decision-1.1`?
2. **Canadian regional residency (FOIPPA s.30.1):** Is **Regional `Standard`** (or `Provisioned` PTU) available for `Microsoft-Decision-1.1` in `canadacentral`, or is only `GlobalStandard` currently offered? If only `GlobalStandard` is available, can it be enabled in **TEST** for `WP-02` synthetic evaluation while tracking Canada-regional GA?
3. **APIM PII redaction (`pii-anonymization.xml`):** Confirm that `/providers/microsoft/v1/systemone` will **not** be broken by the OpenAI `messages`-only PII redaction policy (as happened with `/openai/v1/responses`), and clarify whether PII redaction can be bypassed in TEST or scoped to `state` with legal/currency `excluded_categories`.
4. **Throughput & quota:** What per-tenant RPM/TPM quota will apply to `Microsoft-Decision-1.1` in TEST vs. PROD?

### 6.2 Stage 0 3-Day Compatibility Spike (`WP-02`)

Execute `WP-02` using **synthetic/non-PII data only** on the validated ACA Plan B (or Foundry Hosted Agent if unblocked):

1. **Implement a swappable `DecisionGate` / `RoutingClassifier` interface** supporting both `MicrosoftDecision11Adapter` (`/providers/microsoft/v1/systemone`) and `ChatCompletionsFallbackAdapter` (`/openai/v1/chat/completions`).
2. **Run a head-to-head A/B benchmark** on the 50–80 utterance smoke set across Courts, Housing, and Benefits:
   - Measure **Front Door routing** (Rules + AI Search Top-K + Decision 1.1 vs. Rules + AI Search + GPT-4.1/5 router).
   - Measure **Small Claims specialist gating** (% of turns handled with 0 generative LLM hops via deterministic validation/MCP vs. LLM clarification vs. human escalation).
   - Record `p50`/`p95` latency, estimated cost per 1,000 turns, routing precision/coverage, and raw calibration curves.
3. **Verify circuit-breaker fallback:** Simulate HTTP `429`/`503` and `>800 ms` latency on `/systemone` and confirm seamless fallback to the chat-completions router while `/bcgovhealthcheck` stays `200 OK`.

### 6.3 Production Pilot Gate (`WP-03`)

Promote Decision 1.1 into the Zone 1 production pilot **only after** all four gates pass:
1. **FOIPPA s.30.1 residency cleared** (Regional `Standard` / Canada-pinned deployment in `canadacentral`, or formal OCIO/PIA written approval for Zone 1 anonymized public queries).
2. **>95% routing precision and acceptable coverage** verified on the 200+ SME golden-utterance benchmark, with empirically calibrated thresholds ($P_1$, $\Delta$, and escalation `noul` cutoffs).
3. **Zero false negatives** on crisis/distress and legal-advice escalation test cases, plus confirmed **0 unauthorized capability/tool calls** (`ADR-004`, `ADR-005`).
4. **Private APIM route + PII policy compatibility** verified end-to-end from spoke Container Apps / Foundry subnets.

---

## 7. Sources

- Microsoft Command Line Blog — *Microsoft Decision Model General Availability (Ignite Nov 2026)*: https://commandline.microsoft.com/microsoft-decision-model-ga/
- Microsoft Command Line Blog — *Microsoft Decision 1 Model in Microsoft Foundry*: https://commandline.microsoft.com/microsoft-decision-1-model-foundry/
- Microsoft Tech Community (Azure AI Foundry Blog) — *Introducing Microsoft Decision 1.1: Build Faster, More Efficient AI Applications*: https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/introducing-microsoft-decision-1-1-build-faster-more-efficient-ai-applications-w/4573877
- Microsoft Learn — *Deploy and use Microsoft-Decision-1.1 in Microsoft Foundry*: https://learn.microsoft.com/azure/ai-studio/how-to/deploy-microsoft-decision-1-1
- Internal Workbench Evidence — [BC Gov ALZ & AI Services Hub Experiment (Nov 2026)](alz-ai-hub-experiment-2026-11.md)
- Internal Workbench Architecture — [00-start-here.md](../00-start-here.md), [05-mvp-three-domains.md](../05-mvp-three-domains.md), [06-architecture-principles.md](../06-architecture-principles.md), [adrs/README.md](../adrs/README.md), [work-packages/wp-01a-alz-ai-hub-enablement.md](../work-packages/wp-01a-alz-ai-hub-enablement.md)
