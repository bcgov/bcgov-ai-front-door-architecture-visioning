# Vision: one door, right expertise, right service

## The problem

Government services are commonly organized around ministries, programs, websites, forms, and systems. Citizens experience life events and goals instead: renew a licence, respond to court papers, apply for support, check status, or resolve a debt. Requiring people to understand the organization before they can receive service creates avoidable friction and disproportionately harms people dealing with several programs at once.

## The desired experience

A citizen—directly or through an authorized personal or business AI agent (e.g., Grok, Muse, Duet, Autopilot)—starts at one trusted BC.Gov front door and describes the outcome they need. The front door:

1. understands the broad intent and jurisdiction;
2. asks only the clarifying questions required to route safely;
3. discovers an approved capability using compact registry metadata;
4. hands off structured context, consent, identity state, and provenance;
5. allows the specialist capability to load only its applicable instructions, references, and tools;
6. completes the task where possible, rather than merely pointing to another website; and
7. escalates to a human when confidence, risk, policy, or citizen preference requires it.

## What “one door” does and does not mean

**It means:** a coherent citizen experience, common trust signals, conversational continuity, and reliable routing.

**It does not mean:** one model, one prompt, one central team, one data lake, or one agent with access to every government system.

The architecture deliberately mirrors sensible organizational boundaries: distributed expertise, explicit delegation, scoped authority, local accountability, and shared governance—without forcing citizens to understand those boundaries.

## Outcomes

- Easier 24/7 access through a single intuitive entry point.
- Better routing across organizational boundaries.
- Faster handling of routine service interactions.
- More staff capacity for complex and sensitive work.
- Modular addition of new service capabilities.
- Better insight into unmet citizen needs, with privacy safeguards.
- A reusable pattern that can begin with one service and grow without creating a monolith.

## Guardrails

- Provide legal or policy information within approved boundaries; do not silently cross into professional advice.
- Enforce public/authenticated/internal boundaries in infrastructure and policy.
- Minimize collection and sharing of personal information.
- Preserve provenance and explain the basis of important outputs.
- Red-team prompt injection, impersonation, tool confusion, and cross-agent trust failures.
- Evaluate factual accuracy, task completion, equity, accessibility, escalation quality, and citizen outcomes—not only containment or cost.
