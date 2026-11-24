# Architecture hardening changelog

## 2026-11-24 — Provincial target and Justice/Courts alignment

**Status:** Proposed architecture amendments; no enterprise approval, deployment or application remediation is implied. This review updates the current workbench in place and preserves `history/`. The [entry point](../00-start-here.md), [executive view](../02-architecture.md) and [ADR-016–018](../adrs/README.md#adr-016-production-admission-is-separate-from-poc-connectivity) route to the changes.

### What changed and why

| Area | Update | Rationale / evidence |
|---|---|---|
| [Business](business-architecture.md) | Zone-specific service accountability, human receipt/availability, legal-information boundaries, collection/records approvals | Public guidance, citizen-specific transactions and employee prescribed-form authoring have different authority and human-review obligations |
| [Data](data-architecture.md) | Signed runtime authority vs Search projection vs asynchronous Agent 365; redaction before truncation; field-allowlisted audit/FinOps; lifecycle and DAS-121 mapping | Registry relevance and inventory flags cannot authorize execution; anonymous text and pseudonyms can contain personal information |
| [Application](application-architecture.md) | Enforced `core/clients/hosts` dependency direction, mandatory rule gates, strict Pydantic validation, skill read/script approval split and failure matrix | MAF provides orchestration mechanisms; host parity, authorization and safe failure are app-owned |
| [Contracts](contracts-v0.md) | Proposed bounded payload/deadline/retry/token defaults; A2A/MCP error semantics and auth; publication mapping for existing nested YAML | Prevent unbounded agent loops, confused-deputy tool calls and false production admission; syntax validation is insufficient |
| [Technology](technology-architecture.md) | Private WAF/APIM/ACA topology, distinct identities, verified TLS, Entra-only PostgreSQL, fail-closed Key Vault, digest/SHA-pinned private delivery, capacity/recovery evidence | POC connectivity did not establish production controls; no public endpoint or insecure proxy workaround is acceptable |
| [ACA pattern](patterns/aca-maf-plan-b-deployment.md) and [editable diagram](../diagrams/aca-maf-plan-b-alz-deployment.mmd) | Explicit target topology with gateway authentication and gated Hub/governance paths | Replaces a diagram mixing observed TEST behavior with target assurance; no claim of universal Private Link/SKU compatibility |
| [ADRs](../adrs/README.md) | Added ADR-016 production admission, ADR-017 runtime/approval enforcement, ADR-018 data/governance separation | Preserve earlier decision provenance while recording rationale, alternatives and consequences |
| [Open questions](../04-open-questions.md#2026-11-24-hardening-decisions-and-release-evidence) and [work packages](../work-packages/README.md#hardening-acceptance-amendment--2026-11-24) | Q7–Q13 accountable roles, evidence and release gates; WP-01B startup-failure correction | Resolve platform, identity, contract, retention and operations evidence before real-citizen release |
| [Technology profiles](technologies/README.md) and neighboring patterns | Clarified classifier authority, body-log vs streaming settings, skill approvals, supply-chain gaps and unverified host portability | Keep concise drill-downs consistent with the amended target |
| [Justice bridge](../../JAG-CSO-Assistant/docs/architecture/justice-courts-target-architecture.md) | Local capability/zone mapping, four compliance statuses, finding-to-control traceability and publication gaps | Align the domain without copying provincial specifications or changing its apps/plugins |

### Review evidence and limits

Inspected the six primary vision/architecture/MVP/principle documents, ADR-001–015, all four BDAT views, contract specification/examples, architecture patterns/technology profiles, work packages and [ALZ experiment](../research/alz-ai-hub-experiment-2026-11.md). Justice evidence includes its root guidance, documentation/architecture/strategy indexes, both capability manifests, [security-index](../../JAG-CSO-Assistant/docs/reviews/security-index.md), relevant detailed security findings, DAS-121 rules and the installed MAF skill/landing-zone guardrails. The requested `rules/azure-landing-zone-guardrails.md` is located under `JAG-CSO-Assistant/plugins/jag-azure-platform/rules/`; it was read only.

POC findings are taken from the dated repository reviews, not a new live deployment assessment. No Azure tenant, model route, identity claim or endpoint was probed in this review. Older research retains dated observations; the amended current views govern target decisions. The exact pilot limits in contracts-v0 are local proposed defaults, not Microsoft defaults or measured capacity.

Official sources checked on 2026-11-24:

| Source | Implication for this review |
|---|---|
| [MAF skill tools](https://learn.microsoft.com/en-us/agent-framework/agents/skills) | Default approval applies to skill tools; explicitly distinguish narrowly approved reads from script execution |
| [MAF structured output](https://learn.microsoft.com/en-us/agent-framework/agents/structured-outputs) | Pydantic output support is client/model-dependent; domain validation and fail-safe mapping remain additional controls |
| [ACA networking](https://learn.microsoft.com/en-us/azure/container-apps/networking) and [AFD private ACA origin](https://learn.microsoft.com/en-us/azure/container-apps/how-to-integrate-with-azure-front-door) | Environment visibility differs from app ingress; prove the complete gateway chain for the chosen SKU |
| [APIM MCP security](https://learn.microsoft.com/en-us/azure/api-management/secure-mcp-servers) | Token validation does not replace backend tool/resource authorization |
| [Entra identity planning](https://learn.microsoft.com/en-us/entra/agent-id/how-to-plan-agent-identity-architecture) and [identity types](https://learn.microsoft.com/en-us/entra/agent-id/agent-service-principals) | Blueprint, agent identity and managed-identity credential have distinct roles; cross-zone blueprint separation is BC Gov policy in this design |
| [Foundry hosted agents](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents) | Current hosted A2A supports a restricted v1.0 profile; do not claim legacy `message/send` parity |
| [Model deployment types](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types) | Global or DataZone does not establish Canadian processing; Standard/Regional Provisioned use a specified geography, not a promise of one datacentre |
| [Agent 365 Azure-agent data handling](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/data-residency-protection-compliance-azure-agents) | Governance processing can differ from Azure hosting geography; inspect export defaults and identifiers |
| [PostgreSQL managed identity](https://learn.microsoft.com/en-us/azure/postgresql/security/security-connect-with-managed-identity), [Entra authentication](https://learn.microsoft.com/en-us/azure/postgresql/security/security-entra-concepts) and [TLS](https://learn.microsoft.com/en-us/azure/postgresql/security/security-tls-how-to-connect) | Token authentication and certificate/hostname verification are separate requirements |
| [GitHub secure workflows](https://docs.github.com/en/actions/reference/security/secure-use) | Pin full commit SHAs and use scoped federated credentials |
| [Current FOIPPA](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/96165_03) and [outside-Canada regulation](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/294_2021) | Section 30.1 is repealed; retain Canadian processing as the target constraint and obtain current policy/legal/privacy determinations |

### YAML validation and publication gaps

All **7 YAML contracts** parsed with PyYAML SafeLoader plus duplicate-key rejection; each is a mapping with `apiVersion` or `schemaVersion`, and capability IDs are unique within each repository. **5 provincial examples and 2 Justice manifests** were checked. No YAML files were edited.

This is syntax/basic structure validation, not schema or deployment certification. A shared executable publication schema/adapter is still required by WP-01. The review identified:

- Provincial examples/template omit mandatory normalized runtime fields (including explicit trust zone and operational/approval evidence), contain placeholder/unresolved schema/instruction/endpoint references, and use a legacy handoff shape. Section 9 of contracts-v0 defines the mapping and rejection policy.
- The Justice binder manifest specifies Zone 2 authentication but assurance `none`, references a TEST endpoint while listing production, and lacks an output schema. The form-authoring manifest specifies Zone 3 but points at a POC ACA endpoint and lacks the required disclaimer/output schema. Their `approved` labels are not production permission.
- Exact endpoint audiences, environment bindings, authoritative rule effective dates, human receiver commitments and signed publication approvals must be reconciled before registry admission. A human-readable instruction path into source code is not a verified deployed skill bundle.

### Verification results

- YAML syntax, duplicate-key and per-repository ID checks: **passed for 7 files** using the existing `JAG-CSO-Assistant/temp/.venv` PyYAML installation; system Python lacked PyYAML.
- Local Markdown checks: **239 relative link targets and 41 heading-anchor links passed** across changed documents; `git diff --check` passed in both scopes.
- Updated Mermaid source and embedded deployment diagram: checked for equality. Rendering was attempted with cached Mermaid CLI but Chromium could not start in this environment; visual rendering remains unverified. The initial `npx --no-install` attempt also encountered restricted npm DNS. No new dependency was installed.
- Required repository pytest command: **blocked at collection**, four errors from missing `pymupdf`/`fitz`. No app test pass is claimed.
- Required `database.seed`: **passed against explicitly configured in-memory SQLite**, with bytecode disabled; no cloud database was contacted.
- `terraform fmt -check`: **passed**. `terraform validate`: **blocked** because the existing azapi, azurerm and random provider plugins could not start/load schemas. No infrastructure edits or initialization were performed.
- Protected-path checksum comparison: **637 pre-existing source/document files unchanged**, with no new files in the checked `apps/`, `plugins/` or provincial `history/` trees (dependency/cache directories excluded). Git also reports no app/plugin changes. Existing unrelated workspace edits were preserved.

No commit, push, checkout, deployment or external publication was performed. Architecture changes are reviewable; application remediation, platform compatibility evidence and production approvals remain explicitly tracked.
