# AGENTS.md

## Overview
Architecture workbench for the BC Government AI Front Door: Markdown specifications, Architecture Decision Records (ADRs), YAML capability-manifest examples, and Mermaid diagrams for a federated, progressive-disclosure citizen agent ecosystem on Microsoft Azure and Foundry.

## Architecture & Layout
High-level architectural pointers. For full layout and maintenance rules, see [BC-Gov-AI-Front-Door/00-start-here.md](BC-Gov-AI-Front-Door/00-start-here.md) and [BC-Gov-AI-Front-Door/MANIFEST.md](BC-Gov-AI-Front-Door/MANIFEST.md).
- Current target architecture and TOGAF BDAT views: [BC-Gov-AI-Front-Door/02-architecture.md](BC-Gov-AI-Front-Door/02-architecture.md)
- Architecture Decision Records (ADR-001 to ADR-015): [BC-Gov-AI-Front-Door/03-architecture-decisions.md](BC-Gov-AI-Front-Door/03-architecture-decisions.md)
- Implementation plan & TOGAF work packages: [BC-Gov-AI-Front-Door/implementation-plan.md](BC-Gov-AI-Front-Door/implementation-plan.md) • [BC-Gov-AI-Front-Door/work-packages/README.md](BC-Gov-AI-Front-Door/work-packages/README.md)
- Editable Mermaid source diagrams: [BC-Gov-AI-Front-Door/diagrams/README.md](BC-Gov-AI-Front-Door/diagrams/README.md)
- Capability manifest and handoff examples: [BC-Gov-AI-Front-Door/capabilities/README.md](BC-Gov-AI-Front-Door/capabilities/README.md)

## Core Commands
Documentation-only repository; validate syntax and links before finalizing edits:
- Validate YAML manifests: `python -c "import yaml, glob; [yaml.safe_load(open(f)) for f in glob.glob('BC-Gov-AI-Front-Door/capabilities/*.yaml')]"`
- Render/check Mermaid diagrams: `npx -y @mermaid-js/mermaid-cli -i <diagram.mmd> -o <out.svg>`

## Non-Negotiable Rules / Invariants
- Agents MUST treat `BC-Gov-AI-Front-Door/00-start-here.md` as the authoritative entry point and iterate rather than rewrite from scratch.
- Agents MUST preserve historical provenance under `BC-Gov-AI-Front-Door/history/` and `BC-Gov-AI-Front-Door/source-material/` without silent rewrites.
- Architecture updates MUST keep the runtime capability registry (Azure AI Search + Cosmos DB) distinct from the out-of-band governance plane (Microsoft Agent 365).
- Protocol boundaries MUST keep A2A v1.0 for agent-to-agent delegation and MCP over Streamable HTTP (`/mcp`) via Azure API Management for agent-to-tool access.
- Trust boundaries (Zone 1 public, Zone 2 authenticated citizen, Zone 3 employee) MUST be enforced outside prompts via separate Entra Agent Identity Blueprints and policy filters.
- Agents NEVER commit secrets, credentials, tenant IDs, or unredacted personal citizen information.

## On-Demand Skills & Reference Index
- Read [BC-Gov-AI-Front-Door/06-architecture-principles.md](BC-Gov-AI-Front-Door/06-architecture-principles.md) when evaluating new design proposals or trade-offs.
- Read [BC-Gov-AI-Front-Door/04-open-questions.md](BC-Gov-AI-Front-Door/04-open-questions.md) when scoping architecture reviews, privacy/legal checks, or research tasks.
- Read [BC-Gov-AI-Front-Door/05-mvp-three-domains.md](BC-Gov-AI-Front-Door/05-mvp-three-domains.md) when planning the 3-day prototype or Zone 1 production pilot.
- Read [BC-Gov-AI-Front-Door/research/external/bc_gov_ai_front_door_architecture_research.md](BC-Gov-AI-Front-Door/research/external/bc_gov_ai_front_door_architecture_research.md) when verifying Microsoft/Azure service capabilities and constraints.
