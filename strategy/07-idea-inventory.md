# Idea Inventory Register

**Branch / Team:** BC Government AI Front Door  
**Last Updated:** 2026-11-27

> **Guardrail:** Items in this inventory represent *possibilities under exploration* ("What might we do?"), **not** approved or committed work.

| Idea ID | Idea type (`Problem` / `Opportunity` / `Solution` / `Experiment`) | Linked problem ID | Short Title | Problem / Opportunity | Source | Strategic Alignment (`OBJ-X` / `CAP-X`) | Potential Value | Key Assumptions / Constraints | State (`raw` / `explored` / `validated` / `candidate` / `deferred` / `rejected` / `promoted`; Problems: `observed` / `validated` / `sized` / `addressed` / `resolved` / `accepted`) | Suggested Next Step | Next review date and trigger | Decision History |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [IDEA-001](ideas/IDEA-001-bcgov-enterprise-workflow-platform.md) | `Opportunity` | N/A | Hybrid AI and deterministic workflows via BC Gov Common Workflow Platform | Leverage BC Gov's enterprise workflow platform (abstraction layer over n8n Enterprise) to combine AI agents/skills with deterministic flows, event listeners (webhooks, email, queues, Oracle DB, SharePoint), CHEFS/CDOGS/Common Notifications, human-in-the-loop tasks, and case-management API calls | Briefing notes (Joe Craig, Adv Solutions; Kevin, ED Innovation & Transformation) & user intake, 2026-11-27 | Unmapped (`03`/`05` not yet initialized) | Operational, Service, Financial (avoid pure-AI spend on deterministic steps and costly BPM licenses) | Underlying n8n engine may be swapped later; long-running flows require upper user-task layer or shorter sub-workflows; must align with AI Front Door trust boundaries and APIM/MCP | `raw` | `Research` (formal discovery session / early-adopter fit) | 2026-12-11 (or upon discovery session scheduling) | `2026-11-27`: Created as `raw` `Opportunity` via intake triage |
