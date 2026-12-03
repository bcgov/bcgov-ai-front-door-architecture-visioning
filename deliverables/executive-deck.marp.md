---
marp: true
theme: default
paginate: true
style: |
  section {
    font-family: 'BC Sans', 'Noto Sans', sans-serif;
    background-color: #FAF9F8;
    color: #2D2D2D;
    padding: 48px 56px;
  }
  section.title-slide, section.closing-slide {
    background-color: #013366;
    color: #FFFFFF;
    border-bottom: 8px solid #FBD389;
  }
  section.closing-slide {
    background-color: #252423;
    border-top: 6px solid #FBD389;
    border-bottom: none;
  }
  h1, h2 { color: #013366; font-weight: 700; }
  section.title-slide h1, section.title-slide h2, section.closing-slide h1, section.closing-slide h2 {
    color: #FFFFFF;
  }
  table { font-size: 0.85em; width: 100%; border-collapse: collapse; }
  th { background-color: #013366; color: #FFFFFF; padding: 8px 10px; text-align: left; }
  td { border-top: 1px solid #D8D8D8; padding: 8px 10px; }
  .columns { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; }
  .ack { margin-top: 28px; padding-top: 12px; border-top: 2px solid #FBD389; font-size: 0.72em; color: #E2ECF7; }
---

---

<!-- _class: title-slide -->

# BC Government AI Front Door
## One door, right expertise, right service

Government of British Columbia • Executive Overview • Architecture & Service Design • 2026-11-24
<div class="ack">We acknowledge with respect that the Government of British Columbia operates on the traditional territories of Indigenous Peoples across the province, and we recognize their continuing relationships with the land.</div>

---

## The problem and the one-door vision

Citizens experience life events and goals, not ministry org charts.
- One door means a coherent citizen experience, common trust signals, and reliable routing.
- Outcome-first: the door discovers content, workflows, forms, specialist agents, and human services, and uses an agent only where reasoning adds value.
- It does NOT mean one AI model, one central team, or one giant data lake.
- Ministries keep ownership of their own rules, approvals, and specialist services.
---

## Know -> Decide -> Reason (portable, deterministic-first AI)

<div class="columns">
<div>

### Deterministic-first AI (Microsoft Agent Framework)

- Know: Standard rules enforce formats, valid choices, reviewed answers, and legal limits (no AI calls)
- Decide: Fast classification (Microsoft Decision 1.1) routes requests and checks draft answers
- Reason: Generative AI handles genuine ambiguity and plain-language nuance only

</div>
<div>

### Two cloud hosting options, one codebase

- Azure Container Apps: Proven live in B.C. Gov's private Azure Landing Zone with full network control
- Foundry Hosted Agents: Managed Microsoft agent hosting option for future multi-session services
- Same ministry capability runs on both—zero rewrite and no early platform lock-in

</div>
</div>
---

## How we keep it safe and scalable

<div class="columns">
<div>

### For citizens and staff

- Plain-language routing without knowing ministry boundaries
- Loads only what the selected service needs: content, rules, then scoped tools
- Warm handoffs to staff for complex or high-risk cases

</div>
<div>

### Governance and privacy

- Public, signed-in citizen, and staff access strictly separated
- Minimal facts passed between services—never full transcripts by default
- Independent static website fallback if AI services degrade

</div>
</div>
---

## Proof before production

<div class="columns">
<div>

### What the prototype shows

- The design runs in B.C. Government's private cloud
- Clear rule checks answer without calling an AI model
- Routing and hosting choices stay swappable

</div>
<div>

### What must be proven before release

- Private network path, real workload identity, and no public endpoint
- Personal information removed before text is shortened or logged
- Named owners accept evidence; a healthy test endpoint is never approval

</div>
</div>
---

## Incremental delivery stages

| Stage | Focus | Approval gate |
| --- | --- | --- |
| Phase 0 | Small Claims private-cloud prototype verified live; synthetic secure-capability discovery, A2A, MCP and form proof | AI Hub & security check |
| Stage 1 | Public read-only guidance pilot + static website fallback | Privacy & zero-retention sign-off; named owners |
| Stage 2 | Guided ministry tasks & governed external AI assistants | Stage 2 privacy & cost tracking |
| Stage 3 | Signed-in citizen services (BC Services Card) + staff handoff | Identity, legal, & AIA sign-off |
---

## Immediate decisions needed
- Select the smallest evidence-backed capability set: Small Claims is the demonstrated seed; historical ministry examples are not an approved portfolio.
- Approve the 3-day technical check using synthetic (non-personal) data only.
- Confirm zero-data-retention and Canadian data residency for the public pilot.
- Approve and verify the regional ingress topology: AFD, Application Gateway WAF v2, APIM, then private ACA; include DRS 2.2, bot protection, healthy probes, direct-origin blocking, and the Public Cloud UDR service request.
- Confirm ministry subject-matter experts to build initial service test sets.
- Confirm how shared form and document processing platforms are discovered, and how identity and residency are evidenced (proposed).
- Name accountable owners for each work-package gate and review the security recommendations (ADR-019 to ADR-022).
---

<!-- _class: closing-slide -->

## Thank you

Government of British Columbia • Executive Overview

<div class="ack">We acknowledge with respect that the Government of British Columbia operates on the traditional territories of Indigenous Peoples across the province, and we recognize their continuing relationships with the land.</div>
