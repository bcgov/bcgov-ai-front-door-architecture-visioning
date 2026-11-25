# Technology Profile: Foundry IQ (Azure AI Search)

> **Catalog:** `TECH-007` (`target`, Zone 1) and `TECH-017` (`deferred`, Zones 2/3). **Decision:** retain the existing Azure AI Search service entries; Foundry IQ is a product rename, not a separate service or new technology.
>
> **Evidence reviewed:** Microsoft Learn documentation on 2026-11-25. Product capabilities, API availability, regional support, network requirements, and data terms can change; verify them again before implementation.

## 1. What It Is

Microsoft now calls Azure AI Search **Foundry IQ (Azure AI Search)**. The search service, resource provider (`Microsoft.Search`), resource type, endpoint, REST APIs, SDK package names, RBAC roles, and billing are unchanged. Existing applications do not need code changes because of the rename.

The service provides two related but distinct levels of control:

- **Search APIs and indexes:** direct control over indexing, query construction, keyword/vector/hybrid retrieval, filters, and application-managed grounding.
- **Knowledge sources and knowledge bases:** higher-level managed connections and retrieval orchestration. Agentic retrieval can plan/decompose a query, select sources, search in parallel, rerank, and return grounded results with citations. A knowledge base can be shared by multiple agents.

Ingestion and query-time retrieval are separate concerns. Indexed sources require an ingestion and refresh path; remote sources can be queried at runtime without becoming an owned, curated copy of the source content.

## 2. Fit in the BC Government AI Front Door

- Keep Zone 1 Search as the shared capability registry and the preferred index for authoritative, public BC Government content. Continue to treat Search results as discovery/grounding data, never as authorization.
- For government-owned websites, prefer a governed ingestion pipeline into an owned index when the requirements include source provenance, content versioning, freshness, withdrawals, retrieval evaluation, and predictable BC-owned scope. Preserve the existing metadata and release controls in [data architecture](../data-architecture.md).
- Consider knowledge bases and agentic retrieval when query decomposition, multi-source retrieval, or managed agent integration provides measurable value over the existing direct-search path. Evaluate citations, freshness, answer quality, latency, cost, failure behavior, and control of query-planning models before adopting it as a runtime dependency.
- Keep Cosmos DB's deferred role for BC-owned transactional task/idempotency state distinct. Foundry IQ does not make Cosmos DB the default vector store; do not duplicate knowledge vectors without a specific, evaluated requirement.
- The November 2026 AI Services Hub experiment records that AI Search is not exposed through the shared Hub and that the current plan is a spoke-owned Search service. Foundry IQ branding in Microsoft Foundry does not establish that the BC Gov AI Services Hub offers this service; confirm availability with its owner.

### Public-web knowledge source is not a site index

Foundry IQ's Web Knowledge Source uses Grounding with Bing Search and/or Bing Custom Search at query time. It can restrict results to or exclude domains, but it does not represent a reviewed, owned crawl of the selected BC Government websites. Its web content is LLM-summarized and returned as cited summaries. It may complement indexed sources where policy permits; it is not a substitute for a curated BC Government content index when ownership, comprehensive coverage, versioning, and controlled withdrawal matter.

Microsoft's terms state that Customer Data sent to Web Knowledge Source flows outside Azure compliance and geographic boundaries, the Microsoft Data Protection Addendum does not apply, and the feature is not supported in private or sovereign clouds. **Do not use it for citizen-query data under the current Front Door target without explicit privacy, legal, security, and service-owner approval.** Domain allow-lists do not change those data terms.

## 3. Availability and Security Boundaries

- Microsoft Learn lists agentic retrieval as available in **Canada Central**. However, feature availability is not uniform: for example, Microsoft Retriever 1 is listed only in Japan East, North Europe, West Central US, and West US 3. Verify the exact API version, feature, deployment mode, and region for each design.
- As documented in November 2026, `2026-10-01` is the stable Search Service API for several agentic retrieval capabilities, including model-backed planning, low/medium reasoning effort, and answer synthesis. Other capabilities remain preview or have separate prerequisites; do not describe all Foundry IQ features as generally available.
- A private agent-to-Search connection does not secure Search's outbound connections to source systems, embedding/query-planning models, remote sources, or asset storage. Evaluate each traffic path, identity, authorization, and supported private-link option independently. Managed identity/RBAC is not network isolation.
- Treat preview APIs and portal features as optional experiments, not production foundations, until their terms, support, regional availability, and BC Government approval are confirmed.

## 4. Decision Record and Follow-up

**Current position:** keep `TECH-007` as the Zone 1 target and `TECH-017` deferred for Zones 2/3. Use the existing direct-index/search architecture as the baseline; evaluate knowledge bases or agentic retrieval as an enhancement, not as a required rename migration.

Before adopting Foundry IQ knowledge APIs or remote web sources, confirm the approved service and API versions, Canada-region feature support, Hub versus spoke ownership, end-to-end network paths, source permissions, privacy/data terms, and operational cost/support model. The AI Services Hub's Search exposure remains unverified beyond the November 2026 experiment.

## 5. Sources

- [What is Foundry IQ?](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq)
- [Azure AI Search / Foundry IQ service overview](https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search)
- [What's new in Foundry IQ](https://learn.microsoft.com/en-us/azure/search/whats-new)
- [Foundry IQ region support](https://learn.microsoft.com/en-us/azure/search/search-region-support)
- [Create a Web Knowledge Source](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-web)
- [Network security for agentic retrieval](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-network-security)
- [BC Gov AI Services Hub profile](bc-gov-ai-services-hub.md) and [data architecture](../data-architecture.md)
