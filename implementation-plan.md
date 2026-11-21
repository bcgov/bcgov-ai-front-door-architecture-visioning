# High-Level Implementation Plan (TOGAF ADM Aligned)

> **Status:** Planning baseline — no production build or deployment is authorized until Stage 0 gates and OCIO/PIA/STRA approvals are met.

This plan sequences the BC.Gov AI Front Door from pre-spike readiness through provincial scale, mapping each stage to **TOGAF ADM** phases and concrete **Work Packages** under [work-packages/](work-packages/README.md).

## Phase Mapping (TOGAF ADM → Delivery Stages)

| Stage / Plateau | TOGAF ADM Phase | Work Packages | Entry / Exit Gate |
|---|---|---|---|
| **Pre-Spike Preparation** | **Preliminary & Phase A** *(Architecture Vision & Contracts)* | [WP-01](work-packages/README.md#wp-01-pre-spike-landing-zone--contracts-v0), [WP-01A](work-packages/wp-01a-alz-ai-hub-enablement.md), [WP-01B](work-packages/wp-01b-small-claims-v2-maf-specialist.md) | Contracts v0 frozen; `/24` subnet budget, second `/24` request, and hub firewall egress requests filed; AI Services Hub enablement/exemption, private APIM, Decision 1.1, and Foundry vs. ACA Plan B gate resolved ([Nov 2026 ALZ findings](research/alz-ai-hub-experiment-2026-11.md)); Small Claims V2 MAF reference specialist validated on ACA; 200-utterance SME eval track started. |
| **Stage 0: 3-Day Compatibility Spike** | **Phase B / C / D** *(Target BDAT Validation)* | [WP-02](work-packages/README.md#wp-02-stage-0-private-network-compatibility-spike) | `Q1–Q6` answered with live private-network evidence in Canada Central; Plan B triggered if any `Q` fails; 50–80 utterance smoke eval passes. |
| **Stage 1: Zone 1 Public Pilot** | **Phase E / F** *(Opportunities, Solutions & Migration)* | [WP-03](work-packages/README.md#wp-03-stage-1-zone-1-public-pilot--static-fallback) | Cross-domain regression >95% precision + coverage; asymmetric signing & `<= 60s` kill-switch verified; independent static fallback live in Canada Central/East; Zone 1 PIA/STRA complete. |
| **Stage 2: Deterministic Tasks & External Agents** | **Phase F / G** *(Implementation Governance)* | [WP-04](work-packages/README.md#wp-04-stage-2-deterministic-mcp-tasks--external-agent-ingress) | 1 deterministic MCP workflow per domain; two-tier external AI agent ingress (A2A + read-only MCP + signed `agent-card.json`); W3C FinOps attribution live. |
| **Zone 2 Identity Spike & Stage 3 Pilot** | **Phase G / H** *(Change & Identity Governance)* | [WP-05](work-packages/README.md#wp-05-zone-2-cross-tenant-identity-spike--authenticated-pilot) | 2-day Zone 2 identity spike resolves Entra External ID (BCSC) ↔ Entra Agent ID cross-tenant token flow (or RFC 8693 Plan B); CIBA-style HITL confirmation proven; Zone 2 PIA/STRA approved. |
| **Provincial Scale & Organic Onboarding** | **Phase H** *(Architecture Change Management)* | [WP-06](work-packages/README.md#wp-06-provincial-scale-ministry-onboarding--agent-365) | Automated ministry manifest onboarding + cross-domain regression gate; S2/dedicated Search split by index count; PTU commitments; Agent 365 sync (pending FOIPPA/licensing sign-off). |
