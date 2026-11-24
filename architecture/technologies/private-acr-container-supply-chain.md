# Technology Profile: Private Azure Container Registry and Container Supply Chain

> **Catalog:** `TECH-018` (`target`, Zones 1–3) • **Role:** the only source of runtime images for ACA Plan B and any Foundry hosted agent. Public registries are blocked by landing-zone policy.
>
> **Used by:** [ACA Plan B deployment](../patterns/aca-maf-plan-b-deployment.md) (`CI -- OIDC Image Push --> ACR`, `AcrPull` managed identity) • **Work packages:** `WP-01`, `WP-01A`, `WP-01B`, `WP-02`, `WP-03`

## 1. Plain-Language Mental Model

Every image is built in CI, scanned, pushed to a **private** registry by GitHub OIDC (no stored credentials), and pulled by a managed identity. Nothing runs from a public registry.

```text
GitHub Actions (OIDC) ──push──▶ Private ACR (PE, public access off) ──AcrPull (MI)──▶ ACA environment
                                      │
                                      └──(post-2026-06-25 project)──▶ Foundry hosted agent image pull
```

## 2. Verified Practice (Plan B, live)

- `public_network_access_enabled = false`; access over a Private Endpoint (Hub policy attaches DNS; keep `lifecycle { ignore_changes = [private_dns_zone_group] }`).
- Managed identity `AcrPull` for ACA; **no admin user, no static credentials**.
- CI gates: `hadolint`, `trivy`, `pip-compile` (version-pinned lockfile; GA-only packages per [MAF profile](microsoft-agent-framework.md)).
- Pinned third-party images brought in with `az acr import`; no public pulls at build or run time.
- Build for **linux/amd64** (Foundry hosted agents require x86_64; build with `--platform linux/amd64` on Apple Silicon).

### 2.1 Evidence from `small-claims-agent-app`

- Terraform (`infrastructure/main.tf`) reads the registry as a data source and deploys the Container App from `<login_server>/<repository>@<digest>`, so the running image is **pinned by digest**, never by a mutable tag.
- The `Dockerfile` builds from `python:3.12-slim-bookworm`, installs only the version-pinned `requirements.txt` (pip-compile, no hashes) (GA `agent-framework-core==1.26.0`, `agent-framework-openai==1.18.2`), runs as non-root `uid 1001`, and has a `/health` container probe.
- Pre-release Foundry and A2A extras are kept out of the runtime image (`requirements-foundry.in`), so a Foundry image would be a separate build with its own scan pass.
- Not yet shown in the app: image signing or SBOM attestation, and a linux/amd64 build check for the hosted-agent path.

## 3. Foundry Hosted Agent Requirements

| Requirement | Detail (Learn, 2026-11-22) |
|---|---|
| Private ACR | Only Foundry projects created **after 2026-06-25** can pull from a network-secured registry; older projects need public reachability, which ALZ policy forbids |
| ARM audience policy | `azureADAuthenticationAsArmPolicy=enabled` (per catalog) |
| Image size | Checked **after conversion**, with a per-CPU-tier maximum; larger images leave less `$HOME` storage |
| Python hygiene | Set `PYTHONNOUSERSITE=1`; install dependencies in the image, not with `pip install --user` |
| Secrets | None in images or env vars; use managed identity and Key Vault |

## 4. Open Items

Registry SKU and geo-replication (Premium needed for Private Link) vs. cost; image signing and SBOM attestation; vulnerability-scan SLA for promotion to Zones 2 and 3.

## 5. Sources

[Hosted agents: Private networking](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) • [Deploy a hosted agent: container requirements](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent#container-requirements)

## 6. Promotion requirement (2026-11-24)

The POC evidence above does not close supply-chain gaps. The target requires base and deployed image digests, hash-locked dependencies, SBOM/scan/provenance bound to the promoted image, full SHA-pinned Actions/reusable workflows and narrowly scoped OIDC environment subjects. Build and promote through a private runner; never temporarily expose Terraform state. See [technology controls](../technology-architecture.md#6-transport-secrets-database-and-delivery-controls).
