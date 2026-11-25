# Architecture principles

> **Status:** Core working principles for the BC Government AI Front Door architecture. Every proposed component or design trade-off should be evaluated against these principles; they do not by themselves constitute enterprise approval.

## 1. Outcome-first discovery: citizen and external-agent intent first; no wrong door

Design government services so people and their authorized external agents can state an outcome without knowing which ministry, website, agent, form, or system provides it. Discover governed service capabilities, not just agents: authoritative content, deterministic workflows/APIs, web forms, specialist agents, and human services.

**Implication:** Route to the smallest suitable, authorized capability; use an agent only when reasoning or coordination adds value. Expose governed machine-readable routes alongside accessible web/mobile and human channels, preserve provenance and service-owner accountability, and measure success by citizen effort, routing correctness, and service outcomes—not channel containment.

## 2. Progressive disclosure is the core scalability mechanism

Keep always-available routing context small and load only what the selected capability requires: `compact signed capability manifest → authoritative content or selected agent instructions/skills → relevant references → scoped APIs/MCP tools, form route, or human service`.

**Implication:** Parent routers index only declarative discovery metadata (outcome, purpose, intents, exclusions, trust zone, channel, protocol, and escalation) and never load descendant instructions, RAG sources, or tool catalogues until selected.

## 3. Centralized governance; federated domain discovery and execution

Apply enterprise-wide inventory, identity, lifecycle, security, privacy, and assurance controls centrally while domains own their recursive registries, routing rules, specialist behavior, and evaluation sets.

**Implication:** The front-door pattern repeats at domain boundaries (BC.Gov → Courts → Provincial Court → Small Claims), preserving domain SME accountability without requiring one central runtime or monolith.

## 4. Separate discovery from authorization; enforce trust boundaries outside prompts

Semantic relevance answers "what might help?"—never "what may this caller access?" Anonymous public (Zone 1), authenticated citizen (Zone 2), and government employee (Zone 3) boundaries are enforced in infrastructure and policy, not prompt text.

**Implication:** Deterministic policy filters (trust zone, audience, identity assurance, approval, health) run before semantic ranking and again at invocation via **one Entra Agent Identity Blueprint per trust boundary** (with distinct `AgentIdentity` registrations per domain), **separate Azure AI Search services across trust zones** (separate indexes within Zone 1 initially), and separate APIM products. External agent payloads are treated as untrusted input with out-of-band confirmation for Zone 2 writes.

## 5. Typed, minimal-context handoffs

Delegate across A2A v1.0 boundaries using a versioned, structured envelope containing only the required intent, goal, verified facts, provenance, consent, identity assurance, constraints, and correlation ID—never the full transcript by default.

**Implication:** Typed handoffs improve data minimization, interoperability, testability, auditability, and safe retries.

## 6. Make uncertainty explicit

Do not route arbitrarily when confidence is low, inputs are ambiguous, or statutory thresholds are unclear.

**Implication:** Apply **deterministic-first controls**—combine proven traditional software validation (declarative skill-owned `step-rules.json` for formats such as postal codes/phones/names, valid enum choices, aliases, reviewed FAQs, and hard statutory thresholds like CRT `<= $5,000` vs. Small Claims `$5,001–$35,000`) ahead of any generative model. Reserve LLMs for genuine out-of-the-box ambiguity, nuanced plain-language clarification, or synthesis; ambiguous cases trigger focused clarifying questions, explicit choices, or human escalation.

## 7. Humans remain part of the service system

People remain available for complex, sensitive, novel, high-impact, or citizen-requested cases, as well as quality assurance, exception handling, and incident response.

**Implication:** Every capability declares escalation triggers and a warm human route (e.g., via Service Bus) with enough context so citizens do not have to start over; state-changing actions require explicit confirmation and policy-defined HITL gates.

## 8. Keep architectural concerns separate

Treat **agents** (reasoning/coordinating actors), **skills/instructions** (procedures), **knowledge/references** (authoritative RAG/rules), **MCP/tools/APIs** (scoped actions/data), **runtime services** (hosting, state, gateways), and the **governance/control plane** (Agent 365, Entra, Defender, Purview) as distinct layers.

**Implication:** Avoid conflating administrative inventory (Agent 365) with runtime discovery (AI Search + Cosmos DB), or mixing agent-to-agent delegation (A2A v1.0) with agent-to-tool access (MCP over Streamable HTTP `/mcp`).

## 9. Build incrementally and organically; scale by registration

Grow the ecosystem organically from bounded, high-value domains—proving routing, controls, and citizen outcomes first, then expanding as ministries register new capabilities conforming to shared manifest, handoff, and evaluation contracts.

**Implication:** Avoid big-bang, all-of-government rewrites. Onboarding a new ministry, domain, or skill should happen incrementally and plug-in-like via GitOps CI/CD without redesigning the front door.

## 10. Classify developer harnesses separately

Developer control planes and learning benches are synthetic-only harnesses, never runtime capability-registry entries. Local listeners bind to loopback with authentication, origin/CSRF and host checks; container runtime control is isolated from model credentials. A deployed harness uses authenticated private ingress, separate non-production credentials and a low workload quota. Copying a harness into an agent does not grant production readiness (SVR-06; WP-01C and ADR-016).
