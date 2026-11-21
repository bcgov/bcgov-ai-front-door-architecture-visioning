# Mermaid diagrams

These `.mmd` files are editable source diagrams. They intentionally separate vision, runtime discovery, progressive disclosure, Microsoft implementation options, trust boundaries, and request flow so one crowded diagram does not have to explain everything.

| File | Purpose |
|---|---|
| `conceptual-architecture.mmd` | One-page conceptual architecture |
| `federated-discovery.mmd` | Recursive domain registries and front doors |
| `progressive-disclosure.mmd` | Manifest → instructions → references → tools |
| `microsoft-implementation.mmd` | Working Microsoft implementation hypothesis |
| `data-architecture.mmd` | TOGAF Phase C Data: registries, vector DBs, signed skills, session state, Agent 365 telemetry |
| `information-systems-architecture.mmd` | TOGAF Phase C Application/IS: callers, Foundry agents, A2A v1.0, APIM `/mcp`, systems of record |
| `technology-landing-zone.mmd` | TOGAF Phase D Technology: BC Gov Azure Landing Zone hub/spokes, Entra Blueprints, Defender |
| `aca-maf-plan-b-alz-deployment.mmd` | Active immediate deployment baseline: ACA Plan B + MAF 1.0 in BC Gov ALZ + private AI Services Hub APIM (`WP-01B`/`WP-02`) |
| `maf-specialist-workflow-sequence.mmd` | Runtime turn sequence inside a MAF 1.0 V2 specialist (`TurnGateExecutor` → `ClarifyAgentExecutor` → `SkillsProvider` → Hub `/chat/completions` + deterministic PDF boundary) |
| `trust-boundaries.mmd` | Public, authenticated, and internal separation |
| `request-sequence.mmd` | End-to-end Courts/Small Claims request |
| `architecture-evolution.mmd` | Lineage from Small Claims through the current model |

Render with Mermaid Live, a Mermaid-enabled Markdown viewer, or Mermaid CLI. `microsoft-implementation.mmd` reflects the November 2026 Microsoft/Azure target architecture research (subject to BC Government architecture, privacy, and licensing review).
