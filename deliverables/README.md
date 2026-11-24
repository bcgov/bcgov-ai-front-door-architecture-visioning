# Deliverables

Audience-ready pages generated from the architecture workbench: HTML site (`index.html`, executive brief, architecture on a page, technical architecture, POC plan, technology profiles, diagram gallery), SVG diagrams in `images/`, and the executive deck (`executive-deck.marp.md`, `executive-deck.pptx-spec.json`).

**Everything here except `data/` is generated. Never hand-edit HTML, SVG or the deck; the next build overwrites it.** The editable layer is `data/*.json`, which is summarised from the architecture Markdown (`02-architecture.md`, `architecture/`, `adrs/`, `work-packages/`, `diagrams/*.mmd`, ...).

## Prerequisite

The `strategic-planning` plugin from `strategic-planning-workbench` must be installed globally (`apm install`, see its `INSTALL.md`; this repo needs a version that includes `deliverable_lock.py`). Set the script path once per shell:

```bash
S=~/.claude/skills/rendering-strategic-visuals-and-decks/scripts
```

## What is deterministic and what is not

| Content | How it stays current |
|---|---|
| Latest ADR, ADR and TECH ranges and counts, work-package IDs, diagram count | `{{adr.range}}`, `{{tech.count}}`, `{{wp.ids}}`, `{{diagram.count}}` and similar tokens in the JSON, expanded at render time. Use a token, never a hardcoded number. List them with `python3 $S/deliverable_lock.py facts` |
| Diagram images | Converted from `diagrams/*.mmd` on build when the `.mmd` is newer |
| Narrative summaries, claims, decisions | LLM edit of the page JSON. Staleness is detected deterministically by hash (below) |

## Lifecycle when sources change

Sources change whenever a person or agent edits the Markdown (new vision, guidance, ADR, work package, diagram), in this repo or the workbench.

1. **Detect:** `python3 $S/deliverable_lock.py status`. Compares the SHA-256 of each page's source files (declared in `data/sources.json`) with `data/sync.lock.json`. States: `ok`, `stale`, `unstamped`.
2. **Plan:** `python3 $S/deliverable_lock.py worklist --diff` shows each stale page, the changed source files and their diffs since the last stamp. Read only those.
3. **Update the JSON** in `data/` to match the sources. Keep claims consistent with the Markdown (which is the source of truth), label unapproved items as proposed, and replace any hardcoded ADR/TECH range or count with a token. If the sources changed but a page is still accurate, tell the user and confirm before stamping.
4. **Stamp:** `python3 $S/deliverable_lock.py stamp <page>.json`. This records "the page reflects those sources". Stamp only after step 3; never use `--all` to silence the worklist.
5. **Render when the user asks** (not after every edit): `python3 $S/build_deliverables.py` from the repo root. It refuses stale or unstamped pages, validates every page JSON, expands tokens, renders the site and deck, converts changed diagrams and checks links. Use `--check` to validate without writing; `--skip-mmd` if Mermaid CLI is unavailable.
6. **Review** `git diff`, then commit the JSON, `sync.lock.json` and the regenerated output together.

If a source Markdown file is edited, tell the user the deliverables are stale (run `status`) even if they have not asked to render.

## Adding a page or a source

- New page: add it to `data/site.json` (label, filename, type, input) and create the JSON; add an entry for it in `data/sources.json`.
- New source feeding a page: add its path or glob to that page's list in `data/sources.json` (`$defaults` extends the default set). A new file matching an existing glob marks the page stale automatically.
- Page types and JSON shapes: the skill's `assets/schemas/` (`executive-brief`, `architecture-on-a-page`, `diagram-gallery`, `logic-model`, `executive-deck`). Brand rules: its `references/bc-gov-visual-and-brand-style.md` (sentence case, no emoji, Indigenous acknowledgment).
- Binary `.pptx` is delegated to the `bc-gov-design-system` skill using the pptx-spec output.

## Optional enforcement

A pre-commit hook or CI job running `python3 $S/deliverable_lock.py status` (exit 1 when stale) prevents Markdown changes from landing without the JSON being refreshed or confirmed.

To improve a renderer, schema or script, follow the companion-repo routine in [AGENTS.md](../AGENTS.md).
