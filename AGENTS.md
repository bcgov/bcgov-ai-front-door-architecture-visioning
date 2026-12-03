# AGENTS.md

## Overview
Architecture workbench for the BC Government AI Front Door: Markdown specifications, Architecture Decision Records (ADRs), YAML capability-manifest examples, and Mermaid diagrams for a federated, progressive-disclosure citizen agent ecosystem on Microsoft Azure and Foundry.

## Architecture & Layout
High-level architectural pointers. For full layout and maintenance rules, see [00-start-here.md](00-start-here.md) and [MANIFEST.md](MANIFEST.md).
- Current target architecture and TOGAF BDAT views: [02-architecture.md](02-architecture.md)
- Architecture Decision Records (ADR-001 to ADR-022): [adrs/README.md](adrs/README.md)
- Implementation plan & TOGAF work packages: [implementation-plan.md](implementation-plan.md) • [work-packages/README.md](work-packages/README.md)
- Editable Mermaid source diagrams: [diagrams/README.md](diagrams/README.md)
- Capability manifest and handoff examples: [contracts/README.md](contracts/README.md)
- Generated audience deliverables (HTML site, SVGs, exec deck): `deliverables/` — see [Updating deliverables](#updating-deliverables)

## Core Commands
Documentation-only repository; validate syntax and links before finalizing edits:
- Validate YAML manifests: `python -c "import yaml, glob; [yaml.safe_load(open(f)) for f in glob.glob('contracts/*.yaml')]"`
- Render/check Mermaid diagrams: `npx -y @mermaid-js/mermaid-cli -i <diagram.mmd> -o <out.svg>`

## Non-Negotiable Rules / Invariants
- Agents MUST treat `00-start-here.md` as the authoritative entry point and iterate rather than rewrite from scratch.
- Agents MUST preserve historical provenance under `history/` without silent rewrites. `source-material/` is git-ignored and local-only (original conversation artifacts); never re-add it.
- Architecture updates MUST keep the runtime capability registry (Azure AI Search + Cosmos DB) distinct from the out-of-band governance plane (Microsoft Agent 365).
- Protocol boundaries MUST keep A2A v1.0 for agent-to-agent delegation and MCP over Streamable HTTP (`/mcp`) via Azure API Management for agent-to-tool access.
- Trust boundaries (Zone 1 public, Zone 2 authenticated citizen, Zone 3 employee) MUST be enforced outside prompts via separate Entra Agent Identity Blueprints and policy filters.
- Agents NEVER commit secrets, credentials, tenant IDs, or unredacted personal citizen information.

## On-Demand Skills & Reference Index
- Read [06-architecture-principles.md](06-architecture-principles.md) when evaluating new design proposals or trade-offs.
- Read [04-open-questions.md](04-open-questions.md) when scoping architecture reviews, privacy/legal checks, or research tasks.
- Read [05-mvp-three-domains.md](05-mvp-three-domains.md) when planning the secure federated capability proof, 3-day compatibility spike, or Zone 1 production pilot.
- Read [research/external/bc_gov_ai_front_door_architecture_research.md](research/external/bc_gov_ai_front_door_architecture_research.md) when verifying Microsoft/Azure service capabilities and constraints.
- Read [research/alz-ai-hub-experiment-2026-11.md](research/alz-ai-hub-experiment-2026-11.md) when checking empirical BC Gov Azure Landing Zone, AI Services Hub, and ACA Plan B constraints.

## Updating deliverables
`deliverables/` is **generated output**: HTML, SVGs and the deck are rendered from `deliverables/data/*.json`, which summarise the architecture Markdown. Never hand-edit generated files. Full procedure: [deliverables/README.md](deliverables/README.md).

- **Prerequisite:** the `strategic-planning` plugin installed globally via `apm install` (see `../strategic-planning-workbench/INSTALL.md`); scripts are in `~/.claude/skills/rendering-strategic-visuals-and-decks/scripts/` (`$S`).
- **After editing any source Markdown** (`02-architecture.md`, `architecture/`, `adrs/`, `work-packages/`, `diagrams/*.mmd`, ...): run `python3 $S/deliverable_lock.py status`. If pages are stale, tell the user, and update them when asked or as part of the task.
- **Deterministic first:** use `{{adr.range}}`, `{{tech.count}}`, `{{wp.ids}}`, `{{diagram.count}}` tokens for mechanical facts; for narrative, run `worklist --diff`, edit the JSON, then `stamp <page>.json` (only after the edit or an explicit confirmation).
- **Render only on request:** `python3 $S/build_deliverables.py` (refuses stale pages; `--check` validates only). Then review `git diff`.

## Companion Skill Repositories & Skill Evolution Routine
This project is also used to refine and improve strategic planning, architecture development, platform/DevOps, and agent skills in sibling repositories located one level up (`../`):
- `../strategic-planning-workbench/` — strategic planning, logic models, TOGAF BDAT architecture practices, and BC Gov visual rendering (see `../strategic-planning-workbench/INSTALL.md`)
- `../bcgov-devops-platform-workbench/` — BC Gov platform & DevOps skills for Azure Landing Zones/OIDC/Terraform, OpenShift Emerald, and GitHub Actions/Rulesets (see `../bcgov-devops-platform-workbench/install.md`)
- `../agent-plugins-skills/` — companion agent plugins and skills (see `../agent-plugins-skills/INSTALL.md`)
- `../JAG-CSO-Assistant/plugins/` — `jag-azure-platform` plugin for Protected B BC Gov Azure Landing Zone operations (Bastion/jumpbox, AI Services Hub & Foundry references, network/policy guardrails, GitHub Actions OIDC, and PBMM baseline workflows; inspect `plugins/` only unless asked otherwise)

When work here reveals improvements needed in a skill, plugin, script, asset, or reference in any companion repo, follow this routine (preserving separation of concerns so platform/CI/CD details stay in `bcgov-devops-platform-workbench` and planning/architecture practices stay in `strategic-planning-workbench`):
1. In the target companion repo, create a new feature branch (`git checkout -b <feature-branch>`).
2. Implement and validate the changes to the skill/plugin, scripts, assets, or references.
3. Commit and push the feature branch to `origin`.
4. Open a pull request and merge it into `main`.
5. Switch back to `main`, run `git pull origin main`, and delete the feature branch.
6. At the very end, run the global `apm install` targeting `claude`, `agy`, `codex`, and `copilot` as documented in that repo's `INSTALL.md`.
