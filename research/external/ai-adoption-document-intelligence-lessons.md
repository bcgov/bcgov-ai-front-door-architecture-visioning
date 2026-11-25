# Research: `ai-adoption-document-intelligence` (shared document-intelligence platform)

**Status:** learning material, not a template. Read-only source and documentation review of a local clone (last commit 2026-11-06). Nothing was deployed or run, and the project describes itself as under active development. Combined context, meeting notes and other BC Gov implementations: [document-processing-platform-lessons](../document-processing-platform-lessons.md).

## What it is

A group-scoped (multi-tenant) platform for document upload, OCR, classification, workflow orchestration, model labelling and training, human review and benchmarking.

| Layer | Implementation |
|---|---|
| API | NestJS, PostgreSQL (Prisma) |
| UI | React single-page app (workflow builder, labelling, review queue, billing) |
| Execution | Temporal worker running a generic graph-workflow interpreter |
| Engines | Azure Document Intelligence; Foundry-hosted LLMs; Content Understanding and a third-party document AI as experiments |
| Storage | MinIO locally, Azure Blob in cloud |
| Identity | Keycloak SSO for people, API keys for programmatic callers |
| Deployment | Terraform for Azure resources, Kustomize and OpenShift tooling, a monitoring stack, backup and load-test notes |
| Notifications | A small adapter for the common BC Gov email service (CHES), so a workflow can notify people without a bespoke mailer |

The public overview also lists more than 30 built-in activities (OCR, field extraction, validation, confidence filtering, model training, review routing, parallel execution, conditional branching) and an extension model: new activities extend a base class and register in the activity registry. Workflows are defined as JSON; the UI offers a JSON editor with a synced read-only graph view, and a full visual editor is still in development.

## Patterns worth adopting

1. **Workflow as data.** A workflow is a versioned graph with typed node kinds (activity, switch, map, join, child workflow, poll-until, human gate). Activities come from a registry, library workflows are reusable, and workflow lineage and versions are tracked. A new form type or business area is a new workflow, not a new application.
2. **Workflow as API.** Any workflow can be run through `POST /api/workflows/:id/runs`, with an input schema derived from its declared inputs. This is the shape of an async capability that Front Door can discover and call.
3. **Human review as a workflow state.** A human gate parks the run. A review session has a lock with expiry, an append-only decision history and field-level correction types. Approval or rejection signals the workflow to continue. This maps directly onto a `needs_review` state in an async task contract.
4. **Prove it before you cut over.** First-class datasets, ground truth, scheduled benchmark runs and baseline comparison. This is what a vendor replacement needs as evidence.
5. **Per-tenant cost control.** Usage is metered per group from a versioned rate file, with optional monthly caps that block work before it starts. Money is stored as decimals, not floats.
6. **Retention is explicit.** Independent janitors, each disabled by default and controlled by its own setting, cover documents, review history and related records, and the docs say exactly what each deletes and keeps.
7. **Bounded design records.** Feature docs and design decisions are written per change, with locked decisions and their rationale.

## Evidence from the experiments (one workload, directional only)

- Eight extraction engines were scored on 40 hand-filled monthly-report forms; cost used 5 samples per engine.
- Best: Document Intelligence layout OCR plus an LLM that receives both the page image and the OCR text, at about 95% of fields correct per form. About two points above managed Content Understanding and about 37% cheaper per page.
- A supervised Document Intelligence neural model came close without an LLM but needs labelling. A very low-cost document-AI engine hit an accuracy ceiling on handwriting.
- Generative engines still produce false values. The report concludes confidence thresholds cannot reliably separate them, so high-stakes fields need a comparison source (full or majority human review, ensemble disagreement, or cross-field consistency checks).
- Content Understanding runs on the customer's own model deployment, so it shares that model's regional limits. For the benchmark model, the Canadian regional option was provisioned capacity only. Residency, not engine, drives cost.

## Hosting split: OpenShift for the application, Azure for AI services

Evidence from its deployment docs and diagrams (Silver cluster in the examples):
- **On OpenShift:** the web front end (Nginx), the API, the Temporal server and worker, PostgreSQL (operator-managed with replicas and backup/restore tooling), optional in-cluster object storage for ephemeral or load-test instances, and a Grafana/Loki/Prometheus monitoring stack. Autoscaling, network policies and health probes are in the manifests.
- **On Azure:** Document Intelligence, Foundry-hosted models, blob storage in cloud mode, an API gateway, Key Vault and private endpoints, provisioned with Terraform inside an existing BC Gov network.
- **Between them:** the OpenShift workloads reach Azure services through endpoint and key settings held as secrets. Deployment is driven from GitHub Actions using environment secrets and a service-account token; the docs note some Azure-hosted runners cannot reach the cluster API at all.
- **Exposure:** public routes carry a source-IP allowlist in production only, limited to BC Gov public address ranges, other clients get HTTP 403 at the router. A caller from an Azure landing zone is not automatically inside that range; confirm its egress path before assuming reachability.

This is the same hybrid shape as the SDPR and FOI implementations (on-premises or private-cloud compute with Azure AI services), so it appears to be the norm for ministry teams rather than an exception.

## Gaps and risks to treat as checks

- **Identity:** Keycloak and API keys, not Entra workload identity. Front Door callers need a gateway-fronted bridge, or an Entra option.
- **Not in operational production** per the meeting notes; operating model, support and funding are unconfirmed.
- **Landing-zone friction** reported elsewhere: the training studio was unavailable and a tunnelling workaround was used. Confirm what the production hosting model needs.
- **In-product AI assistant:** it runs with permissions bypassed in its first milestone and composes workflows. Any similar agent that edits workflows in our context needs approval gates.
- **Single-workload evidence:** no court forms have been tested. Re-measure on the proposed proof of concept.

## What changed in our architecture

- Business architecture: form and document processing as a shared service (value stream 4).
- Contracts: async task profile (§3b) now carries a review-policy reference and states that confidence alone never accepts a high-stakes field.
- Data architecture: document-processing data contract (§7a) covering references-not-bytes, retention and residency.
- Technology catalogue: `TECH-024` to `TECH-026`.
- Open questions: identity bridge and residency evidence for the platform.
