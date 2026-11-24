# Technology Profile: BC Gov AI Services Hub (Shared Model Gateway)

> **Catalog:** `TECH-023` (`spike_verify`) • **Role:** the shared, hub-subscription model gateway that tenants call for Azure OpenAI chat/embeddings and Document Intelligence. It is **a model gateway, not an agent host**.
>
> **Deep-Dive Evidence:** [research/alz-ai-hub-experiment-2026-11.md](../../research/alz-ai-hub-experiment-2026-11.md) • **Used by:** [ACA Plan B deployment](../patterns/aca-maf-plan-b-deployment.md), [MAF specialist workflow sequence](../patterns/maf-specialist-workflow-sequence.md) • **Gate:** `WP-01A`

## 1. Plain-Language Mental Model

Landing-zone policy (`Deny deployment of selected Azure AI Services`) stops project teams creating their own Foundry/AI Services accounts. Teams instead call a **shared hub** that fronts models through its own APIM. In our architecture the Hub is the **only model transport** for the MAF `clients/` layer today.

```text
Spoke ACA app (MAF clients/)  ──private endpoint──▶  Hub APIM (privatelink 10.x)  ──▶  Azure OpenAI / Doc Intelligence
                                                      └─ per-tenant policies (e.g., pii-anonymization.xml)
```

## 2. What Works Today vs. What Is Blocked (Nov 2026 experiment)

| Capability | Status | Detail |
|---|---|---|
| `/openai/v1/chat/completions` | **Works (HTTP 200)** | `gpt-4.1*`, `gpt-5*`, `gpt-5.6-luna/sol/terra`, `text-embedding-3-*`; MAF uses `OpenAIChatCompletionClient` |
| Document Intelligence, Storage proxy | Enabled | Storage proxy authorization model still an open question |
| `/openai/v1/responses` | **Blocked (HTTP 400)** | Per-tenant `pii-anonymization.xml` only understands chat `messages`, rewriting the body and rejecting `input` |
| Foundry Agent Service / `api/projects` | **Not exposed** | `ai_agent.enabled = false` across hub config |
| AI Search, Speech, Content Understanding | Not exposed | Opt-in only; we plan our own spoke AI Search |
| Microsoft Decision 1.1 | Present in Azure, **not routable** via tenant gateway | See [Decision 1.1 profile](microsoft-decision-1-1.md) |
| Public hub host from ALZ egress | HTTP 403 from the public App Gateway WAF | Use the **private APIM endpoint** instead |

## 3. Constraints That Shape Our Design

- **Residency:** observed tenant deployments are `GlobalStandard` fronted from Canada East. Confirm an approved Canadian-geography `Standard` or Regional Provisioned deployment before real citizen input; DataZone does not mean Canada-only. See [current interpretation](../business-architecture.md#privacy-and-residency-interpretation).
- **PII redaction side-effects:** entity masking replaces names and addresses with `#`, which breaks form-intake workflows when those fields are sent to a model. Keep exact form fields in deterministic processing; any category exception needs privacy review and must not become blanket redaction disablement.
- **SDK detail:** deployment URLs with `?api-version=...` must be split into `default_query` before stripping `/chat/completions`.
- **Secrets:** Hub keys land in Key Vault with a 90-day expiry (`Enforce-GR-KeyVault`); ownership and rotation path is open question 6 in the research.
- **Portability:** because `clients/` is swappable, a future `/responses`, Decision 1.1 or Foundry-hosted client replaces the adapter without touching `core/`.

## 4. Open Questions (tracked in `WP-01A`)

Private APIM officially supported from all spoke subnets; PII redaction vs. Responses API; `ai_agent.enabled` roadmap or spoke exemption; Regional `Standard` deployments; Decision 1.1 exposure in Canada Central/East. Full list: research §5.

## 5. Related Profiles

[APIM AI Gateway](azure-api-management-ai-gateway.md) (our spoke gateway, distinct from the Hub's) • [Hosting profiles](hosting-profiles-aca-vs-foundry.md) • [MAF](microsoft-agent-framework.md)
