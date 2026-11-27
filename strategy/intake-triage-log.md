# Intake triage log

**Branch / team:** BC Government AI Front Door  
**Date:** 2026-11-27  
**Source:** User conversation and briefing notes from Joe Craig (Adv Solutions solution architect) and Kevin (ED, Innovation and Transformation)

| Item | Commitment state (`Heard` / `Considering` / `Approved` / `Running` / `Ongoing` / `Not applicable` for natures that are not commitments) | Nature (`Problem` / `Opportunity` / `Solution` / `Experiment` / `Delivery` / `Operational` / `Research` / `Training` / `Driver` / `Risk` / `Strategy change` / `Assumption or constraint` / `Exception` / `Decision` / `Blocker` / `Team change` / `Action item`) | Sponsor and approval date | Owner | Capacity confirmed (source) | Parent (if work package) | Destination (skill and mode) | Flags (`Funding request` / `Shadow Operation` / `Capacity unconfirmed` / `Orphaned` / `Mixed, split`) | Reason |
|---|---|---|---|---|---|---|---|---|---|
| Leverage BC Gov Common Workflow Platform (abstraction layer over n8n Enterprise) to combine AI agents/skills with deterministic workflows, event listeners, notifications, human-in-the-loop tasks, and case-management API updates | `Considering` | `Opportunity` | None | Unassigned | No | N/A | `developing-and-managing-strategy` (`Ideas`) -> `IDEA-001` (`Opportunity`, `raw`) | — | Possible benefit with no single solution or committed work chosen yet; early-adopter discovery offered. |

## Open questions

- Should `IDEA-001` remain a single platform-level opportunity for now, or should specific candidate experiments from the briefing notes (accessibility/court-registry inbox routing, CSO binder validation) be split into linked `Experiment` rows? (Owner: User / AI Front Door lead)
- How should the BC Gov Common Workflow Platform integrate with AI Front Door protocol and trust boundaries (APIM `/mcp`, A2A v1.0, Entra Agent ID)? (Owner: Architecture review)
