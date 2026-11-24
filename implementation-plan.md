# Unified implementation roadmap and migration plan

**Baseline:** 2026-11-24, Stage 3 planning synthesis of the [Stage 1 changelog](architecture/architecture-hardening-changelog.md), [Stage 2 review](architecture/security-vision-review.md) and [Justice action plan](../JAG-CSO-Assistant/docs/reviews/architecture-hardening-implementation-plan.md). Proposed for architecture-owner review; no deployment or remediation is claimed. Historical sequence provenance is preserved in `history/`.

The Open Group Architecture Framework (TOGAF) Architecture Development Method (ADM) supplies the governance structure. Phases B/C/D describe business, data/application and technology targets; E selects solution increments and transition architectures; F sequences work, costs and dependencies; G governs implementation and admission; H manages change. They are iterative, not delivery-stage labels: every plateau below needs G assurance, and every changed assumption returns through H. Requirements management spans all packages. The earlier Stage 0/1/2/3 delivery names remain for continuity and are distinct from review Stages 1/2 and the three Justice execution waves.

## Transition architectures and gates

| Plateau | Packages and ADM alignment | Entry → measurable exit | Justice alignment |
|---|---|---|---|
| T0 — controlled synthetic POCs | WP-01C; E/F/G | Stage 2 findings → plugin baseline verified first, then binder, then remaining apps; no open Critical/High for the candidate scope; synthetic configuration and no production registration | Wave 1a plugin → 1b binder → 1c other apps |
| T1 — versioned target contracts | WP-01 + WP-01A; Preliminary/A, B/C/D decisions, E/F planning | Stage 1/2 designs → approved schemas/fixtures, ADR-019–022 reviewed, Hub/path/identity decisions captured; missing residency limits work to synthetic data | Wave 2 contract and identity prerequisites |
| T2 — compatibility evidence (former Stage 0) | WP-01B + WP-02; B/C/D validation and G | Plugin/POC gates + contract freeze → private ACA/API Management (APIM) chain and exact Entra identity tests, protocol parity, backend bypass denial, supply-chain and fail-closed proof; Q1–Q8/Q10/Q12/Q14 scoped outcomes | Wave 2 integration; Wave 3 tests accompany it |
| T3 — Zone 1 public pilot (former Stage 1) | WP-03 + WP-03A; E/F transition and G | T2 + Q9 processing evidence → service/privacy/security/records approvals, >95% routing precision and coverage, zero unauthorized calls, p95 ≤8s, measured fallback/retraction/recovery, 200+ evaluations | Small Claims and eDivorce admission; harnesses excluded |
| T4 — deterministic tools/external ingress (former Stage 2) | WP-04 + WP-03A; F/G | T3 → per-call MCP authorization, result validation, external-client replay controls, signed/cache-safe Tier A, one tested workflow per domain and stage privacy/security approval | P2-05/P2-13; domain tools only after gates |
| T5 — authenticated citizen pilot (former Stage 3) | WP-05 + WP-03A; C/D identity validation, F/G | Identity spike may start earlier; pilot requires T3 and applicable T4 tool controls → actual citizen delegation, action-bound single-use approvals, durable idempotency, CSO attestation interoperability and records/consent approval | Binder P2-07/08/15; separate Zone 3 Form Builder lane P2-09 needs Q16, not citizen OBO |
| T6 — governed expansion | WP-06; H with G onboarding | Earlier plateau gates → automated domain admission without routing regression; capacity measured; Agent 365 export only after Q13 | Reusable templates and pinned schema adoption |

Zone 3 Form Builder can finish its private workforce lane independently of Zone 2 citizen delegation, but cannot share an unapproved mixed-zone boundary or enable an unproved low-code channel. ACA Plan B is the baseline; Foundry remains optional under WP-01A. A denied platform capability means redesign or defer, never public-access bypass.

## Dependency and priority rules

1. **First, WP-01C / Wave 1a:** fix plugin scripts, state exposure/locking, pins, transport, host templates and conformance tests. Generated sample acceptance precedes regeneration of any app. Live workflow copies receive the same fixes before use.
2. **Next, Wave 1b:** binder and Form Builder authentication, private ingress, artifacts, fail-closed secrets/results, encoding, database TLS and containers. Then **Wave 1c:** Small Claims, local Front Door, test bench and eDivorce. Cross-cutting P1 IDs are split by target; completing one target does not close the whole ID.
3. WP-01/01A architecture and platform evidence can progress alongside Wave 1. WP-02 cannot close before the schema, ADR and plugin gates. WP-01B consumes the secured Small Claims baseline; import/health checks alone are insufficient.
4. Wave 2 implements target contracts and zone boundaries. WP-03A assurance starts with Wave 1 fixtures and closes in Wave 3; it is not a late testing phase. No circular dependency requires apps to pass new lint rules before the plugin can be fixed: the plugin passes clean generated fixtures first, then each app must pass before its gate.
5. WP-03/04/05/06 admission is scoped per capability, environment and version. Unknown owner decisions block the affected release; they do not prevent unrelated documentation or synthetic test work.

## Migration governance and resourcing

[Work-package register](work-packages/README.md) names accountable roles, dependencies and exit evidence; [Justice execution matrix](../JAG-CSO-Assistant/docs/planning/architecture-hardening-execution-matrix.md) gives exact target files and verification commands for every P1/P2/P3 ID. Roles are allocation requests, not named assignments. The architecture board must assign people and accept ADRs; platform, Hub, identity, Justice, security operations, privacy and records teams estimate capacity/cost before scheduling. Durations, budget and approved delivery dates remain Unknown. The existing 3-day compatibility and 2-day identity spikes are investigation timeboxes, never automatic gate closure.

Each implementation PR records work item, source finding, contract/ADR version, tests, accountable reviewer and evidence location. Privileged-tool, stateful, auth, signing, compliance-status or privacy-boundary changes require the Justice forensic-code-auditor gate. Failed evidence returns the item to its owner; exceptions need named risk acceptance, expiry, compensating controls and re-test date, and cannot waive repository invariants or production identity/privacy gates.

Release packs bind source revision, image digest, dependency lock, schema/adapter version, policy bundle and test timestamps. Rollback selects a previously approved digest/contract-compatible release; never restores public ingress, expired keys, revoked skills or fail-open statuses. Data migrations require backup/restore and forward/backward compatibility evidence. Keep remote state and a verified replacement before teardown.

## Planning validation and handoff

The [execution matrix](../JAG-CSO-Assistant/docs/planning/architecture-hardening-execution-matrix.md) separates checks performed in this planning pass from future implementation commands. YAML syntax is not publication approval. All 15 SVR gaps from [security-vision-review.md](architecture/security-vision-review.md#5-residual-gaps) have design disposition via [ADR-019–022](adrs/README.md) and updated BDAT/contract views; operational closure remains with the work packages. Both original Stage 2 reviews remain unchanged as dated evidence.
