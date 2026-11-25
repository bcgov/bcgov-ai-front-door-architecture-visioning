# Research: shared document-processing (IDP) platform as a discoverable capability

Status: research note from a Ministry of Social Development and Poverty Reduction (SDPR) briefing and demo, recorded without personal names. Treat it as second-hand and unverified until the platform owner supplies a technical walkthrough. Nothing here changes an ADR.

## Why this matters to Front Door

Front Door should not implement handling for each of the hundreds of court forms, or the thousands of forms across government. A shared document-processing platform already does the hard part (capture, OCR, extraction, validation, review, routing). Front Door's job is to **discover** that platform's capabilities and **hand off** to them, the same way it hands off to any other capability. This is the reusable-forms-processor idea in [shared-orchestrator-headless-capabilities.md](../architecture/patterns/shared-orchestrator-headless-capabilities.md) tier 2, scaled to paper and scanned input.

## What was described (as reported)

- **Problem:** SDPR's paper monthly report, about 70,000 per month, partly mailed in, scanned on a secure LAN, then keyed in by staff at 5-10 minutes per document across two screens.
- **Platform shape:** many input channels (email, web upload, mobile capture, public forms, scanners) feed a common OCR engine, then **customizable workflows**, then post-OCR processing (classification, LLM clean-up, validation), then user-defined destination, permissions/security and output format. The output is an API payload that integrates with the downstream case-management system (ICM).
- **Human in the loop:** a confidence score gates auto-processing. Low-confidence documents go to a review queue; documents that fail case or contact matching go to staff.
- **Hybrid hosting:** an upload service and message queue on an on-prem container platform; a custom OCR worker on-prem and an Azure OCR worker calling Azure document AI services; results returned to ICM.
- **Admin UI (reported):** upload; document list; template models with training-readiness checks (minimum labelled samples); reference-data tables; HITL review queue; visual workflow editor with typed activity nodes (sources, flow control, OCR clean-up, OCR quality, document handling, sub-workflows, wait-for-approval); classifiers; groups; billing; confusion profiles; benchmarking; a workflow-authoring agent.
- **Tenancy and onboarding:** tenants configured through Terraform. A tenant picks the services it needs (Foundry project, OpenAI, document intelligence, Blob, APIM, containers).
- **Platform constraint reported:** the studio used to train custom document models was not available in the government landing zone; a tunnelling proxy was used as a workaround and does not scale, so the team built its own interface.
- **Benchmark reported:** on one hand-filled, scanned, key-value workload (40 samples, eight approaches), a custom pipeline (Azure OCR plus an LLM call given both the image and the OCR text) scored about 2 percentage points above Azure's managed Content Understanding service and was about 37% cheaper per page. The report itself says the result is directional, specific to that workload, and not a general ranking. A lower-cost OCR engine was far cheaper but could not recover handwriting.

## Platform status and ownership (from meeting notes)

- **Owner:** the CITZ AI Team of Excellence. It is described as reusable by teams with similar needs, covering ingestion, OCR, business-logic workflows, human review, benchmarking and downstream integration.
- **Not yet in operational production.** Its suitability for justice will feed a broader transformation assessment and executive recommendation, so Front Door must not assume availability or a service-offering date.
- **It is a wrapper and workflow layer around Azure Document Intelligence**, not a replacement for it.

## Justice forms proof of concept (proposed)

- A proof of concept on high-volume Supreme Court responses to civil claims, to test extraction accuracy before any integration work or any replacement of the current vendor service.
- Longer-term scope is roughly **418 court forms**. Per-form model training is the main overhead; VLM-based extraction is the suggested way to make that scale practical. This is the case for the reusable platform: Front Door and the court apps should not carry 418 form handlers.
- Open point from the meeting: the operating model and skills needed to run and maintain workflows across hundreds of forms depend on the operating model, integration needs and any extra user-facing features. Unresolved.

## Product naming and availability (verify before use)

The briefing material says Azure Content Understanding is the newer umbrella that brings Azure Document Intelligence together with LLM-powered, schema-based extraction. The meeting notes add that Content Understanding is **not available in Canada**; the team is pursuing it and already supports it at the application level. Confirm current naming, region availability and Protected B approval with Microsoft before putting a product name in a normative document. Neither this claim nor the benchmark above has been verified against Microsoft sources in this repository.

## Other BC Gov implementations using Azure Document Intelligence (read-only source review)

Two further ministry repositories were reviewed from gitignored local clones in `temp/repos/`. Read as learning material, not templates. Source and documentation only; no deployment or test run was inspected, and one repository's own documents mark parts as skeletons or superseded.

**FOI document review (`foi-docreviewer`, with the request-management side in a sibling repository)**
- **Shape:** upload, optional conversion, dedupe, compression, OCR dispatch, Azure OCR, searchable PDF. Redis Streams carry references between stages; ActiveMQ is a separate OCR execution queue; documents stay in S3-compatible storage and never travel in messages.
- **Document Intelligence use:** `prebuilt-read` only, to produce a searchable PDF. A Go worker pulls OCR jobs over the ActiveMQ REST API, downloads via presigned URL, polls Azure, uploads the result and reports each lifecycle step (created, running, succeeded, failed, upload success) to the reviewer API with a shared-secret header. The worker is a fire-and-exit executable run on a schedule on a Windows VM.
- **What it shows:** a queue-plus-status-callback task pattern, hybrid on-prem and Azure hosting (the same shape as the SDPR platform), and per-stage durable job history. The project's own architecture document lists gaps: OCR publication is best-effort with no guaranteed reconciliation, and retry, acknowledgement and dead-letter behaviour is not fully specified.

**Driver medical examination intake (`rsbc-ai-dmer-automation`)**
- **Shape:** intake from the system of record, extraction, a durable-functions workflow (dedupe, case management, normalization, rules), post-processing and an audit read API. The upstream system remains the system of record.
- **Document Intelligence use:** a custom template-mode model for the printed content (checkboxes, identifiers), `prebuilt-ocr` over page regions that carry handwriting, then an LLM to structure the handwritten text. Segmenting regions first improves handwriting accuracy. Confidence thresholds decide which result wins per field; the custom model defines the keys and the handwriting result never adds one.
- **Operational detail worth noting:** the LLM prompt and schema are versioned and the version is recorded on each stage run; a replay guard makes redelivery safe; cut-off detection uses three separate booleans; a CI script builds the custom model and copies trained models (and optionally labelled training data) between environments instead of retraining. Labelling itself cannot be automated. The LLM is hosted in a separate AI Hub subscription and consumed as an external endpoint.
- **Rules engine separate from extraction:** decisions are made by a rules engine (GoRules/Zen) over a normalized ontology, not by the extraction models.

**What the three efforts share (SDPR platform, FOI, DMER)**
Each solves the same problem with its own queues, status model, retries, review and promotion path. That is the strongest evidence that a shared platform pays off, and that Front Door should integrate with it through one capability contract rather than with each pipeline.
- **A common asynchronous capability contract:** submit, task id, status lifecycle (accepted, running, needs-review, succeeded, failed), result reference, and idempotent redelivery. All three converge on queue plus status callback.
- **Typed results with provenance:** engine and model version, prompt and schema version, per-field confidence, and cut-off or quality flags.
- **Deterministic rules stay outside the extraction model,** and the downstream system stays the system of record.
- **Model and template promotion between environments is a CI concern,** not a manual step.
- **Data stays in storage and references travel in messages,** which matches Front Door's data-minimization rule.

Gaps to treat as checks: shared-secret callbacks (FOI) are weaker than Entra workload identity; API-key access to the externally hosted LLM (DMER) conflicts with Front Door's Entra-only direction pending the Hub answer; best-effort handoffs need reconciliation.

## Lessons for Front Door

1. **Do not rebuild it.** The extraction engine, template training and review UI belong to the platform. Front Door treats "process this document" as a capability, discovered through the registry.
2. **The platform is an asynchronous, human-in-the-loop capability.** It does not fit a one-turn chat reply. Its manifest needs the long-running task pattern (task id, status, callback or poll) and a named human-review route, consistent with the existing BC-owned task state in [data-architecture.md](../architecture/data-architecture.md).
3. **Engine choice is the platform's decision.** The benchmark suggests managed services are not always best on accuracy or cost, and results vary by document class. Front Door should depend on the platform's API contract, not on a specific Azure service.
4. **A workflow is data, not code.** The platform's typed activity nodes and versioned workflows echo the tenant-profile idea in [nr-ai-form-lessons.md](external/nr-ai-form-lessons.md): variation is configuration, while rules and actions stay with the platform. Same boundary as Front Door's: configuration describes and tunes a capability and never replaces its rules.
5. **Confidence gating maps to Front Door's deterministic gates.** Confidence thresholds, matching rules and human routes should be reported in typed results, with provenance, not hidden inside free text.
6. **Capture channel is separate from processing.** Web upload, email, mobile capture and scanner are channels; the processing platform is one capability behind them. A citizen-facing upload through Front Door would be a tier 2 declarative form plus a hand-off, subject to the Zone 1 and Zone 2 data-path rules.
7. **Privacy and residency need explicit evidence.** Scanned forms carry identity and income data. Q9 (document intelligence is already named there), Q11 and Q12 apply. Do not route citizen documents through Front Door until the data path, retention and approved service coverage are documented.

## The platform itself (`ai-adoption-document-intelligence`, read-only source review)

This repository appears to be the shared platform described above (the repository's own use-case list names SDPR and FOI). Source and documentation only; nothing was deployed or run, and the project describes itself as under active development. Its last commit was 2026-11-06.

**What it is**
- A multi-tenant (group-scoped) platform: NestJS API, React UI, PostgreSQL, blob storage (MinIO locally, Azure Blob in cloud), and a Temporal worker that runs workflows durably. Azure Document Intelligence is the OCR engine; AI Foundry provides LLM access.
- **Workflows are data.** A workflow is a versioned graph (activity, switch, map/fan-out, join, child workflow, poll-until, human gate) built in a UI or as JSON. Activities (OCR submit/poll, classification, table lookup, transforms, enrichment) come from a registry. Library workflows can be reused as child workflows, and a workflow can be triggered over an API (`POST /api/workflows/:id/runs`) with an input schema derived from the workflow. This is the "form is configuration, not an app" idea, already implemented.
- **Human review is part of the platform.** A `humanGate` node parks the workflow until a reviewer approves or rejects; sessions have locks with expiry, append-only decision history and field-level correction tracking (confirmed, corrected, flagged, deleted). Approval signals the workflow to continue.
- **Operating features:** custom model labelling and training, classifier training, a benchmarking system (datasets, ground truth, scheduled runs, baseline comparison), usage metering with per-group caps, retention janitors, audit events, Terraform and OpenShift deployment, and an in-product AI assistant that composes workflows.
- **Identity today:** Keycloak SSO for people and API keys for programmatic callers. This differs from Front Door's Entra workload-identity direction, so a gateway-fronted integration and an identity bridge are open items.

**Evidence from its experiments (a single workload; treat as directional)**
- Eight extraction engines were scored on 40 hand-filled monthly-report forms. A custom pipeline of Document Intelligence layout OCR plus an LLM that sees both the page image and the OCR text scored highest (about 95% of fields correct per form). It was roughly two points better than managed Content Understanding and about 37% cheaper per page (5 samples per engine). A supervised Document Intelligence neural model was close behind and needs no LLM, but still needs labelling. A low-cost alternative OCR engine was far cheaper per page but had an accuracy ceiling on handwriting.
- **The labelling loop is the scaling cost.** Generative engines match or beat trained templates without per-form retraining. That is the argument for LLM or VLM extraction across hundreds of court forms, subject to a larger sample.
- **Generative engines still fabricate values.** The report concludes confidence thresholds cannot reliably separate fabrications from correct answers on high-stakes fields. The safeguard must be a comparison source: full or majority human review, ensemble disagreement, or cross-field consistency checks.
- **Content Understanding is not a residency shortcut.** It runs on the customer's own model deployment, so it shares that model's regional limits. The report states the benchmark model had only a provisioned-capacity regional option in Canada, which changes cost materially. Residency is therefore a platform decision for the data-residency policy owner, independent of which engine wins.
- Internally, Content Understanding is a two-stage pipeline (document-intelligence OCR and layout, then an LLM over structured markdown). So the engine choice is a configuration behind the platform, not a different architecture.

**What changes for Front Door**
- Front Door should integrate with this platform's workflow-run API through the async task contract (contracts-v0 §3b) rather than reimplement any of it. Its status values and review states map onto the contract: running, awaiting human gate, approved, rejected.
- Confidence alone must not gate acceptance of high-stakes fields. The contract carries a review-policy reference and the AI review capability acts as a second reader, not a replacement for a person.
- The platform's own benchmarking, ground-truth and baseline-comparison features are what courts need to prove accuracy against the current vendor service before cutover. Front Door should reuse that evidence rather than build its own.
- Identity (Keycloak and API keys against Entra), residency of the LLM deployment, and production readiness are the gating dependencies.

## Front Door's supporting role: moving courts off the current vendor service

**Intent (project direction, not an approved plan):** support the team building the shared platform so court forms can move off the current vendor forms-processing service onto the shared platform, with Front Door's agent layer providing the AI review step on top of it. Front Door does not build or operate the processing platform; it helps prove it, defines the contract and consumes it.

- **Start where the evidence is cheapest:** the proposed proof of concept on high-volume Supreme Court civil responses. Measure field-level accuracy, confidence calibration and the share routed to human review against the current service's output on the same forms before any integration or cutover.
- **Replace behind a stable contract (strangler pattern):** keep the current integration surface, route one form type at a time to the shared platform through the async task contract (contracts-v0 §3b), run both in parallel on a sample, and retire the vendor path per form only when agreed exit criteria are met (accuracy, review rate, cost, turnaround, audit evidence).
- **Pivot to AI review:** the platform returns typed fields with confidence and provenance. A Front Door-style review capability then does what rules cannot: flags missing or inconsistent content, explains discrepancies for the clerk and proposes corrections. A person decides, and statutory thresholds stay in deterministic rules. The reviewer capability is registered and discovered like any other, and its output is untrusted until a person confirms.
- **Scale through configuration:** with about 418 court forms, onboarding order, per-form labelling effort and whether VLM-based or zero-shot extraction removes that effort are the deciding questions. Group forms by structure and volume, and start with high-volume, stable forms.
- **Contribute what Front Door already has:** the async task and status contract, registry-based discovery of form types, Entra workload identity for callbacks, privacy-canary and residency evidence checks, and the versioned prompt, schema and model provenance pattern from the DMER review.
- **Dependencies to track:** Content Understanding availability in Canada, studio and training access in the landing zone, platform production readiness and operating model, and the downstream case-management integration owner.

## Open items (need the platform owner)

- When does it reach operational production, and who operates workflows across hundreds of forms (skills and operating model)?
- Is the platform offered as a shared service, and on what intake process and cost model?
- Does it expose a documented API (OpenAPI), authentication model, and per-tenant isolation we can describe in a capability manifest?
- Which Azure services are approved in the landing zone for document training, and what replaced the unavailable studio?
- Latency and throughput for interactive versus batch use.
- Whether it can emit A2A or MCP, or whether Front Door wraps it behind an adapter.
