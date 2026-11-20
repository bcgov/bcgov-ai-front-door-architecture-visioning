# December 3, 2025 — Federated AI for government

## Shared notes, lightly edited for readability

The vision was for each sector to have a domain model/agent grounded in SME knowledge: the questions SMEs answer, the work they do for citizens, and up-to-date information supplied through RAG. People remain in the middle for quality assurance and complex issues. Start with one service area, prove the pattern, assess impacts, iterate, and scale.

Discussion points included:

- comparison with Estonia's Bürokratt model, noting privacy-law differences;
- Australia as a potentially closer comparator;
- early engagement with privacy specialists about what cross-service digital systems can do;
- the difficulty experienced by citizens who interact with several agencies, especially where privacy segregation impedes a complete service response;
- augmenting staff capacity and accuracy rather than aiming for 100% replacement;
- accessibility and outreach lessons from jurisdictions pursuing near-universal digital interaction;
- avoiding a race to the bottom on service-quality KPIs;
- privacy guardrails, red teaming, prompt poisoning, impersonation, and an assume-breach posture;
- A2A, MCP tool constraints, self-assessment loops, explanations, interruption/abandonment, and stochastic testing; and
- the observation that agentic systems mirror human organizations through delegation, trust, proof of correctness, and specialization.

## Diagram concepts shared

The attached diagrams show a Unified BC Assistant with semantic intent routing to federated domain pods for Justice/Public Safety, Housing/SDPR, and Health. Each domain retains an expert model, SME feedback loop, curated examples/logs, authoritative RAG sources, workflows, and MCP actions. The front door returns completed work to the citizen rather than merely pointing to another website.

## Architectural contribution

`Unified BC Assistant → semantic router → federated domain agents → SME/RAG/workflow/MCP ecosystems`

This moved the 2025 central-orchestrator model toward domain autonomy, human quality loops, and explicit assurance concerns.
