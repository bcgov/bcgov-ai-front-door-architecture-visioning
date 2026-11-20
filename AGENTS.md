# AGENTS.md

## Overview
Architecture workbench for the BC Government AI Front Door: Markdown specifications, Architecture Decision Records (ADRs), YAML capability-manifest examples, and Mermaid diagrams for a federated, progressive-disclosure citizen agent ecosystem on Microsoft Azure and Foundry.

## Architecture & Layout
High-level architectural pointers. For full layout and maintenance rules, see [00-start-here.md](00-start-here.md) and [MANIFEST.md](MANIFEST.md).
- Current target architecture and TOGAF BDAT views: [02-architecture.md](02-architecture.md)
- Architecture Decision Records (ADR-001 to ADR-015): [03-architecture-decisions.md](03-architecture-decisions.md)
- Implementation plan & TOGAF work packages: [implementation-plan.md](implementation-plan.md) • [work-packages/README.md](work-packages/README.md)
- Editable Mermaid source diagrams: [diagrams/README.md](diagrams/README.md)
- Capability manifest and handoff examples: [capabilities/README.md](capabilities/README.md)

## Core Commands
Documentation-only repository; validate syntax and links before finalizing edits:
- Validate YAML manifests: `python -c "import yaml, glob; [yaml.safe_load(open(f)) for f in glob.glob('capabilities/*.yaml')]"`
- Render/check Mermaid diagrams: `npx -y @mermaid-js/mermaid-cli -i <diagram.mmd> -o <out.svg>`

## Non-Negotiable Rules / Invariants
- Agents MUST treat `00-start-here.md` as the authoritative entry point and iterate rather than rewrite from scratch.
- Agents MUST preserve historical provenance under `history/` and `source-material/` without silent rewrites.
- Architecture updates MUST keep the runtime capability registry (Azure AI Search + Cosmos DB) distinct from the out-of-band governance plane (Microsoft Agent 365).
- Protocol boundaries MUST keep A2A v1.0 for agent-to-agent delegation and MCP over Streamable HTTP (`/mcp`) via Azure API Management for agent-to-tool access.
- Trust boundaries (Zone 1 public, Zone 2 authenticated citizen, Zone 3 employee) MUST be enforced outside prompts via separate Entra Agent Identity Blueprints and policy filters.
- Agents NEVER commit secrets, credentials, tenant IDs, or unredacted personal citizen information.

## On-Demand Skills & Reference Index
- Read [06-architecture-principles.md](06-architecture-principles.md) when evaluating new design proposals or trade-offs.
- Read [04-open-questions.md](04-open-questions.md) when scoping architecture reviews, privacy/legal checks, or research tasks.
- Read [05-mvp-three-domains.md](05-mvp-three-domains.md) when planning the 3-day prototype or Zone 1 production pilot.
- Read [research/external/bc_gov_ai_front_door_architecture_research.md](research/external/bc_gov_ai_front_door_architecture_research.md) when verifying Microsoft/Azure service capabilities and constraints.
