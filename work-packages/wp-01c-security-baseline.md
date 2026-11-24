# WP-01C — Reusable security baseline and POC containment

**Status:** Proposed. **Owner:** Platform engineering lead with Justice engineering lead; named assignees pending. **Target review:** 2026-12-08. **ADM:** E/F migration planning, G assurance. **Business value:** stop propagating known defects into generated services before investing in target integration.

**Entry:** Stage 2 finding register and authorized implementation scope. **Resources:** plugin maintainer, app maintainers, private-runner/network operator and independent security reviewer; estimates and funding Unknown. **Canonical backlog:** [Justice plan](../../JAG-CSO-Assistant/docs/reviews/architecture-hardening-implementation-plan.md) and [exact file/command matrix](../../JAG-CSO-Assistant/docs/planning/architecture-hardening-execution-matrix.md).

| Gate | Work and deliverables | Acceptance / dependencies |
|---|---|---|
| G1a — plugin first | P1-08/16/17/18/19/23 plugin slices; P2-01 scaffolding and P3-03 linter pulled forward; P3-02 template CI | Injection payloads rejected; no state public toggle; concurrent writer excluded; SHA/digest pins; TLS/SSH fail closed; authenticated private host defaults; passing rendered positive/negative fixtures. Private state access needs operator path; no circular Bastion bootstrap. Existing app failures cannot block fixture acceptance, but cannot be ignored at app gates. |
| G1b — binder next | P1-01/02/06/07/09/10/11/12/13/14 plus binder slices P1-08/20/21/22; live workflow copies | No unauthenticated public forms/API; durable owner-bound artifacts or explicitly temporary synthetic containment; missing secret fails; no false PASS; XSS/XFA/CSV fixtures; verified PostgreSQL TLS; non-root pinned containers. Depends on G1a, owner TTL and private identity/storage operator steps. |
| G1c — remaining POCs | P1-03/04/05/15 and remaining P1-08/11/14/16/20/21/22 slices | Small Claims render cleanup and A2A bounds/auth; local Front Door CSRF/TrustedHost/socket isolation; principal-bound bounded test-bench stores; eDivorce strict inputs; shared headers/rates. Depends on G1b and secure templates; no harness registered. |

G1a requires template tests and checks before generation. For checks needing later policy/telemetry contracts, generated fixtures are strict and advisory legacy-app findings carry explicit P2 owners; every applicable check becomes blocking before that app's admission. No fail-open auth or transport default is advisory.

**Exit:** All applicable gates and item tests pass; source findings have PR/evidence references and required forensic review. WP-02 still must prove platform topology and real identity. The release is a controlled synthetic baseline, not permission to handle citizen data. Do not close P1-01 durable-state acceptance on a RAM workaround.

**Rollback:** Keep previous approved templates and digest references; failed generated output blocks regeneration. Infrastructure replacement needs remote state plus verified private replacement. Rollback never reintroduces public data access, insecure TLS or missing auth.
