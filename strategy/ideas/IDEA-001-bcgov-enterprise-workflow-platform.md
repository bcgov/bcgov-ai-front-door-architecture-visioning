# Idea Record: `IDEA-001` — Hybrid AI and deterministic workflows via BC Gov Common Workflow Platform

- **Maturity Status:** `raw`
- **Idea Type:** `Opportunity`
- **Linked Problem ID (for a `Solution`):** N/A
- **Idea Source:** User intake & briefing notes with Joe Craig (Adv Solutions solution architect) and Kevin (ED, Innovation and Transformation), 2026-11-27
- **Promoted Work Item ID (if promoted):** N/A
- **Outcome of promoted work (if promoted):** Pending
- **Next review date and trigger:** 2026-12-11, or upon scheduling a formal discovery session with Adv Solutions

## 1. Description & Problem Statement
- **What the Idea Is:** Explore using BC Government's Common Workflow Platform (`workflow.apps.gold.devops.gov.bc.ca`)—an enterprise abstraction layer service built on top of n8n Enterprise—to orchestrate hybrid workflows that pair AI agents/skills with deterministic flows, event listeners, notifications, human-in-the-loop user tasks, and case-management API updates.
- **Problem or Opportunity Addressed:** Teams often over-spend on AI for tasks that only need AI at the extraction/interpretation step and should otherwise run deterministically against known rules or data tables. The BC Gov Common Workflow Platform is already live in production, follows the CHEFS common-component pattern, and is seeking early adopters.
- **Stakeholders Affected / Beneficiaries:** BC Gov AI Front Door team, domain/ministry service teams, Justice/CSO and court registry teams, citizens and staff benefiting from faster, more reliable end-to-end service routing.

## 2. Strategic & Capability Alignment
- **Strategic Objectives Supported (`OBJ-X`):** Pending (`strategy/03-target-vision-and-objectives.md` not yet initialized; aligns conceptually with [01-vision.md](../01-vision.md) and [06-architecture-principles.md](../06-architecture-principles.md) on keeping architectural concerns separate and humans in the service system).
- **Business Capabilities Addressed (`CAP-X`):** Pending (`strategy/05-business-capabilities.md` not yet initialized).
- **Potential Value (`Public` / `Service` / `Operational` / `Workforce` / `Risk` / `Financial`):**
  - **Operational / Service:** Event-driven triggers (webhooks, email, message queues, SharePoint, Oracle DB), integration with existing BC Gov common components (CHEFS, CDOGS, Common Notifications, S3/BC Blocks, Azure Document Intelligence / AI Hub), and human-in-the-loop review/approval tasks.
  - **Financial:** Avoids over-spending AI tokens on deterministic checks and avoids high proprietary BPM licensing costs by decomposing long processes into shorter workflows.

## 3. Evidence, Assumptions & Constraints
- **Supporting Evidence (Facts Known Today):**
  - Platform is live in production (`workflow.apps.gold.devops.gov.bc.ca`), launching v1, with Adv Solutions offering formal discovery sessions and early-adopter onboarding.
  - Supports custom nodes (e.g., CHEFS `Read Form Data`), Common Notifications, SharePoint, Oracle DB, webhooks, and AI actions (e.g., Azure Document Intelligence, AI Hub).
  - Candidate use cases noted in the briefing: accessibility inbox monitoring, court-proceeding modification routing to court registry contacts, and CSO digital binder validation/resubmission.
- **Unproven Assumptions Requiring Validation:**
  - The platform's abstraction layer cleanly insulates consumers if Adv Solutions swaps out n8n Enterprise for another engine later.
  - Workflows can be exposed/invoked cleanly behind AI Front Door governance, trust boundaries (Zone 1/2/3), and APIM `/mcp` or A2A v1.0 contracts without duplicating orchestration planes.
- **Dependencies (What Must Exist First):**
  - Formal discovery session with Adv Solutions to confirm APIs, authentication/Entra integration, tenancy, and human-task layer behavior.
- **Constraints (`Policy` / `Legislative` / `Privacy` / `Funding` / `Technical` / `Organizational`):**
  - **Technical:** n8n natively cannot run long-lived processes; long-running flows must use the platform's upper user-task layer or be decomposed into shorter workflows.
  - **Architectural:** Must preserve AI Front Door invariants (separate discovery from authorization; enforce Zone 1/2/3 trust boundaries outside prompts; keep MCP over Streamable HTTP via APIM).
- **Risks & Concerns:**
  - Potential engine swap behind the abstraction layer; coupling domain logic too tightly to n8n-specific node semantics.

## 4. Recommended Next Step & Decision Log
- **Suggested Next Step:** `Research` (formal discovery session with Adv Solutions + architectural fit check against `02-architecture.md` and `06-architecture-principles.md`)
- **Decision History:**
  - `2026-11-27`: Created as `raw` `Opportunity` from user intake and briefing notes.
