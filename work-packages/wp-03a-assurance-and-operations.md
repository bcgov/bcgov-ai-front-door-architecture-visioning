# WP-03A — Assurance and operational acceptance

**Status:** Proposed. **Owner:** Security assurance lead and service operations owner; named assignees pending. **Target review:** 2026-12-08. **ADM:** G implementation governance and H change management. Runs throughout all three Justice waves.

**Entry:** A versioned work item and expected negative cases; final admission additionally requires the relevant WP-02/Wave 2 controls. **Resources:** security test engineer, independent forensic reviewer, operations/on-call, privacy and records owners. Cost, staffing and recovery objectives remain Unknown until accepted.

| Deliverable | Acceptance | Verification evidence |
|---|---|---|
| P3-01/05 negative tests and privacy canaries | No unauthorized operation, false PASS, cross-owner access, unsafe output or canary leakage on success/error/cancellation | Per-app commands in the [execution matrix](../../JAG-CSO-Assistant/docs/planning/architecture-hardening-execution-matrix.md); include assertions and expected denial codes, not only aggregate pass counts |
| P3-02/03/04 CI | Trivy HIGH/CRITICAL, Hadolint, YAML duplicate/schema rejection, SHA pins, actionlint/zizmor and conformance gates across six deployable containers plus plugin fixtures; deliberately bad fixtures fail | Required-check configuration and run IDs; tool/config versions; no unrestricted vulnerability suppression |
| P3-06 forensic review | Stateful/auth/privileged-tool/signing/status/privacy changes audited across all entry points; no authority bypass, replay, unsafe lifecycle or fail-open blocker | `docs/reviews/<service>/forensic/<item-id>.md` in Justice plus human reviewer acknowledgement, bound to exact reviewed diff |
| Security-control resilience | Regional CRL outage fails dynamic dispatch closed; valid independent fallback; guidance withdrawal ≤60s; secret rotation before expiry; wrong CA/host fails | Fault-injection timeline and signed pointer/CRL versions; on-call acknowledgement; tested recovery, not just configured replicas |
| Lifecycle and detection | Approved retention/holds, per-store RTO/RPO, restore/purge and principal isolation; every technology §9 detection exercised | Named records/service/security acceptance; body-free alerts; no unknown mandatory record at admission |
| P3-07 release pack | Manifest admitted against approved schema, image/policy/contract evidence immutable, all Critical/High closed or explicitly accepted where permitted; no waived architectural invariant | Evidence index, owner decisions, expiry for allowed exceptions, rerun triggers and rollback reference |

**Exit:** Release-specific pack accepted before WP-03, WP-04, WP-05 or WP-06 publication. Tool exit codes alone do not prove runtime identity, Canadian processing or retention. Repeat affected gates on schema, host, auth, state, tool, model route or delivery changes.
