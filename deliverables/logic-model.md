```mermaid
%%{init: {"flowchart": {"wrappingWidth": 300, "minNodeWidth": 240}} }%%
flowchart LR

N["<b>Service navigation problem</b><br/><i>Why this exists</i><br/><br/>Citizens must know which ministry, branch, website, or form owns their life event<br/>Cross-ministry friction disproportionately affects people dealing with multiple programs"]

I["<b>Inputs</b><br/><i>What we invest</i><br/><br/>Azure Landing Zone (Canada Central/East), Foundry Agent Service, AI Search, APIM<br/>Entra Agent ID Blueprints and BCSC OIDC (Zone 2)<br/>Ministry SMEs, 200+ golden utterances, and versioned statutory guidance"]

A["<b>Activities</b><br/><i>What we do</i><br/><br/>Define compact capability manifests and typed A2A/MCP contracts (contracts-v0)<br/>Run Stage 0 private-network and Zone 2 identity compatibility spikes<br/>Sign and publish progressive-disclosure instructions (SKILL.md) and authoritative RAG<br/>Maintain independent WORM-locked static fallback and human escalation paths"]

O["<b>Outputs</b><br/><i>What we produce</i><br/><br/>Governed BC.Gov AI Front Door (Zone 1 pilot) and Edge A2A/MCP ingress<br/>Signed capability registry and revocation feed (<= 60s APIM revocation)<br/>200+ automated routing/safety evals and W3C OpenTelemetry audit traces<br/>Warm human escalation handoff (deep-link in Zone 1; Service Bus in Zone 2)"]

IO["<b>Immediate outcomes</b><br/><i>What changes first</i><br/><br/>Citizens state goals in plain language and reach the right ministry capability without org knowledge<br/>Domain agents load only scoped instructions and tools, keeping prompt context minimal<br/>Infrastructure policies block unauthenticated or cross-zone tool calls"]

MO["<b>Intermediate outcomes</b><br/><i>What changes next</i><br/><br/>Faster resolution of routine citizen inquiries across 24/7 digital channels<br/>Higher staff capacity redirected to complex, sensitive, or high-risk cases<br/>Ministries onboard new capabilities via GitOps without Front Door rewrites"]

LO["<b>Long-term outcomes</b><br/><i>Ultimate public value</i><br/><br/>Coherent, accessible one-door citizen experience across B.C. Government services<br/>Sustainable, auditable AI governance without creating a central data or prompt monolith"]

N -->|"justifies"| I
I -->|"enables"| A
A -->|"produces"| O
O -->|"leads to"| IO
IO -->|"contributes to"| MO
MO -->|"contributes to"| LO

classDef need fill:#F4F4F4,stroke:#555555,color:#111111
classDef input fill:#E8F1FA,stroke:#2B6EA6,color:#111111
classDef activity fill:#E5F3F3,stroke:#258080,color:#111111
classDef output fill:#E9F4E4,stroke:#518A3A,color:#111111
classDef immediate fill:#FFF4D6,stroke:#C49102,color:#111111
classDef intermediate fill:#FCE8D5,stroke:#C76B19,color:#111111
classDef longterm fill:#F3E5F5,stroke:#7B4B94,color:#111111

class N need
class I input
class A activity
class O output
class IO immediate
class MO intermediate
class LO longterm
```