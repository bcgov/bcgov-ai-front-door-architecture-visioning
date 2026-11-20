# Workspace manifest

## Core

- `00-start-here.md`
- `01-vision.md`
- `02-architecture.md` — executive architecture hub linking to TOGAF BDAT domain views, `contracts-v0.md`, `technology-catalog.md`, and `architecture-registry.json` under `architecture/`
- `03-architecture-decisions.md`
- `04-open-questions.md`
- `05-mvp-three-domains.md`
- `06-architecture-principles.md` — explicit core principles
- `implementation-plan.md` — high-level TOGAF ADM implementation plan
- `work-packages/README.md` — TOGAF work packages (`WP-01` to `WP-06`)

## Diagrams

Ten editable Mermaid diagrams under `diagrams/` (including TOGAF Data, Information Systems, and Technology Landing Zone views).

## Contracts

Six conceptual YAML/Markdown examples under `capabilities/`.

## Research

Microsoft platform, protocols/registry, assurance, and source links under `research/`.

## History and provenance

Architectural lineage under `history/`; original shared skill and four images under `source-material/`.

## Maintenance convention

- Keep `00-start-here.md` short and authoritative.
- Put current-state architecture in `02-architecture.md`.
- Record durable rationale in `03-architecture-decisions.md`.
- Move answered questions out of `04-open-questions.md`.
- Preserve old designs under `history/`; do not silently rewrite provenance.
- Validate Mermaid, YAML, links, product names, and official references before formal publication.
