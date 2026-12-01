# rhdh-agent-sandbox

[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/rhdh-agent-sandbox)](https://artifacthub.io/packages/helm/rhdh-agent-sandbox/rhdh-agent-sandbox)
[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://maximilianopizarro.github.io/rhdh-agent-sandbox/)
[![Arcade Demo](https://img.shields.io/badge/demo-Arcade-purple)](https://app.arcade.software/share/TpWOUs1YMUqwoA0OxnzS)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Agent-friendly Red Hat Developer Hub 2.1** (`appVersion` 2.1.0) on **OpenShift Developer Sandbox** — umbrella Helm chart **0.2.1** that deploys a fully wired AI developer platform in a single command. This release is Developer Hub 2.1, not the 1.x line. Chart 0.1.11 remains the frozen RHDH 1.10.3 release.

Docs site: **https://maximilianopizarro.github.io/rhdh-agent-sandbox/** (Jekyll → GitHub Pages; share preview `1200×630` OG image).

Interactive walkthrough: **[Building Agentic AI in a Developer Sandbox](https://app.arcade.software/share/TpWOUs1YMUqwoA0OxnzS)** (Arcade).

## What you get

| Component | Description |
|---|---|
| **Red Hat Developer Hub** (RHDH 2.1.0) | Backstage portal with Guest login, Intelligent Assistant, TechDocs, Scorecard, Kubernetes plugin, and the official Developer Hub icon |
| **LiteLLM Proxy** | OpenAI-compatible gateway. Default alias is in-namespace **local-cpu** (llama.cpp). Deploy CPU model registers another alias. Optional LiteMaaS for tool calling. `secrets.maasRhdpApiKey` stays empty in git |
| **OpenShift MCP** | Namespace-scoped ClusterIP tools. Kubernetes MCP stays off. `assistant.mcpInCore` is true; the 0.5B CPU model can stall when tool listing is on |
| **Backstage MCP Actions** | Software Catalog + TechDocs tools on Hub Route `/api/mcp-actions/v1` |
| **Agent Applier** | Catalog-driven BuildConfig + Deployments; Golden Path generates real LangGraph / LangChain.js / LangChain4j agents |
| **Golden Path Templates** | Deploy Agent, DevSpaces AI Workspace, and AI Service select a catalog model and include a default agent specification. Deploy / Remove CPU model |
| **Devfile catalog** | Components for public repositories with a root `devfile.yaml` and an **Open in Dev Spaces** link |
| **Keycloak biometric login** | Off unless `auth.keycloak.enabled=true` (subchart `rhbk-neuroface`) |
| **DevSpaces + Continue** | Preinstalled Continue → LiteLLM; optional Hub MCP from the IDE |
| **OpenClaw (optional)** | Provisioned from sandbox.redhat.com (separate `*-claw` ns); wire Hub MCP via Claw CR |

## Prerequisites

- **OpenShift Developer Sandbox** (free tier) — or any OpenShift ≥ 4.14 cluster
- `oc` CLI logged in (`oc login`)
- `helm` ≥ 3.14

## Quick start

### From source (development)

```bash
git clone https://github.com/maximilianoPizarro/rhdh-agent-sandbox.git
cd rhdh-agent-sandbox

helm dependency update
helm upgrade --install rhdh-agent . \
  --namespace "$(oc project -q)" \
  --set secrets.modelApiKey="$(oc whoami -t)" \
  --set rhdh.openshift.clusterRouterBase=apps.<your-sandbox>.openshiftapps.com \
  --timeout 20m --wait=false
```

### From Helm repository (production)

```bash
helm repo add rhdh-agent https://maximilianopizarro.github.io/rhdh-agent-sandbox
helm repo update

helm upgrade --install rhdh-agent rhdh-agent/rhdh-agent-sandbox --version 0.2.1 \
  --namespace "$(oc project -q)" \
  --set secrets.modelApiKey="$(oc whoami -t)" \
  --set rhdh.openshift.clusterRouterBase=apps.<your-sandbox>.openshiftapps.com \
  --timeout 20m --wait=false
```

Published sandbox `maximilianopizarro5-dev` already has Keycloak. Pass the router base and leave Keycloak on. Do not use `--reuse-values` alone. Leave `secrets.maasRhdpApiKey` empty.

```bash
helm upgrade --install rhdh-agent rhdh-agent/rhdh-agent-sandbox --version 0.2.1 \
  --namespace maximilianopizarro5-dev \
  --set rhdh.openshift.clusterRouterBase=apps.rm2.thpm.p1.openshiftapps.com \
  --set auth.keycloak.enabled=true \
  --timeout 20m --wait=false
```

### From OpenShift Console (Helm form)

Developer Sandbox → **Helm** → install **rhdh-agent-sandbox**. Fill:

1. **Cluster Router Base** — `apps.<your-sandbox>.openshiftapps.com`
2. **OpenShift token (shared models)** — `oc whoami -t` (password field → Secret `rhdh-agent-sandbox-secrets`)
3. **LiteMaaS API key (tool calling)** — LiteMaaS bearer (password field → Secret `litemaas-credentials`)

Leave the Kubernetes API URL empty. Leave **Git revision** empty to pin `v` + chart version (`v0.2.1`) so Golden Path DevWorkspaces clone this release (Continue + Red Hat Security MCP helper come from the chart ConfigMap; no extra form fields). Backend, LiteLLM master, and MCP tokens are auto-generated. Leave the MaaS API key empty.

### From Artifact Hub

Search for **rhdh-agent-sandbox** on [artifacthub.io](https://artifacthub.io/packages/helm/rhdh-agent-sandbox/rhdh-agent-sandbox).

## Configuration

### Required parameters

| Parameter | Description |
|---|---|
| `secrets.modelApiKey` | OpenShift token for sandbox-shared-models oauth-proxy. Run `oc whoami -t`. Refreshes every ~24h. |
| `rhdh.openshift.clusterRouterBase` | Cluster apps domain (e.g. `apps.rm2.thpm.p1.openshiftapps.com`) |
| `secrets.litemaasApiKey` | LiteMaaS bearer for Hub tool calling (`litemaas-qwen`). Stored in Secret `litemaas-credentials`. Recommended for the video / MCP Chat demos. |
| `agents.devspaces.gitRevision` | Git pin for Golden Path workspaces. Default `v` + chart version (`v0.2.1`). |

### Key optional parameters

| Parameter | Default | Description |
|---|---|---|
| `litellm.enabled` | `true` | Deploy the LiteLLM proxy |
| `mcp.enabled` | `true` | Deploy OpenShift/Kubernetes MCP servers |
| `catalog.enabled` | `true` | Mount AI catalog ConfigMap |
| `agents.enabled` | `true` | Sample agents + applier |
| `agents.logLevel` / `agents.applier.logLevel` | `INFO` | Structured UTC logs |
| `rhdh.enabled` | `true` | Deploy Red Hat Developer Hub 2.1.0 |
| `auth.keycloak.enabled` | `false` | Keycloak biometric login. The published namespace `maximilianopizarro5-dev` sets this true |

Full form: [`values.yaml`](values.yaml) + [`values.schema.json`](values.schema.json) (OpenShift Console Helm form).

## Architecture (summary)

```text
Hub Guest ──► Developer Hub 2.1 (Intelligent Assistant / Catalog / Scaffolder)
                 │
                 ├─► LiteLLM ──► local-cpu (and aliases from Deploy CPU model)
                 ├─► LiteMaaS Qwen (optional tool calling)
                 └─► MCP Actions plus ClusterIP OpenShift MCP

Sandbox user ──► DevSpaces Che Code + Continue ──► LiteLLM Route
                 └─► Hub Route MCP Actions (catalog/TechDocs)

Sandbox user ──► OpenClaw (*-claw ns, LiteMaaS Qwen)
                 ├─► kubectl into *-dev
                 └─► Hub MCP Actions (Claw CR mcpServers + claw-proxy allowlist)
```

## Token refresh

```bash
oc patch secret/rhdh-agent-sandbox-secrets -n "$(oc project -q)" --type=merge \
  -p "{\"stringData\":{\"model-api-key\":\"$(oc whoami -t)\"}}"
oc rollout restart deploy/rhdh-agent-sandbox-litellm
```

## Post-install verification

```bash
oc get route -l app.kubernetes.io/name=developer-hub -o jsonpath='{.items[0].spec.host}'
oc get pods -l app.kubernetes.io/instance=rhdh-agent
curl -sk "https://$(oc get route rhdh-agent-sandbox-litellm -o jsonpath='{.spec.host}')/health"
```

## Documentation

| Page | Content |
|---|---|
| [Quickstart](https://maximilianopizarro.github.io/rhdh-agent-sandbox/quickstart/) | Install |
| [Verify](https://maximilianopizarro.github.io/rhdh-agent-sandbox/verify/) | Health checks |
| [Golden Path journey](https://maximilianopizarro.github.io/rhdh-agent-sandbox/journey/) | Deploy Agent carousel |
| [Hub tool calling journey](https://maximilianopizarro.github.io/rhdh-agent-sandbox/tool-calling-journey/) | Lightspeed + MCP Chat tools |
| [DevSpaces journey](https://maximilianopizarro.github.io/rhdh-agent-sandbox/devspaces-journey/) | Continue chat + Hub MCP from IDE |
| [OpenClaw](https://maximilianopizarro.github.io/rhdh-agent-sandbox/openclaw/) | LiteMaaS + **Hub MCP via Claw CR** |
| [OpenClaw journey](https://maximilianopizarro.github.io/rhdh-agent-sandbox/openclaw-journey/) | Provision carousel |
| [Architecture](https://maximilianopizarro.github.io/rhdh-agent-sandbox/architecture/) | Components & tokens |
| [Production considerations](https://maximilianopizarro.github.io/rhdh-agent-sandbox/production-considerations/) | Connectivity Link, RHBK, Vault/ESO, Guardrails, TSSC, TokenRateLimit |
| [Troubleshooting](https://maximilianopizarro.github.io/rhdh-agent-sandbox/troubleshooting/) | Common failures |

Source for Pages is **`docs-src/`** (Jekyll + PatternFly). CI copies `files/techdocs/platform/docs` onto the home, quickstart, architecture, golden paths, and demo pages, then builds `docs/` on `main`.

## OpenClaw ↔ Hub MCP

OpenClaw is **not** a Developer Hub plugin. Wire Hub MCP from the Claw custom resource (`spec.mcpServers` + `credentialRef`, transport `streamable-http`). See [OpenClaw docs page](https://maximilianopizarro.github.io/rhdh-agent-sandbox/openclaw/).

## Uninstall / reinstall

**Chart 0.2.1 (Developer Hub 2.1.0) needs a fresh install** if the namespace still has a 0.1.x release. Embedded PostgreSQL is 18 and cannot reuse the 1.10 PostgreSQL 15 volume. The same break shipped in 0.2.0. Back up Secret `litemaas-credentials`, uninstall, delete leftover chart PVCs, then install tag `v0.2.1`. Details: [Upgrade to 0.2.0](https://maximilianopizarro.github.io/rhdh-agent-sandbox/upgrade-0.2.0/). The frozen 1.10 line stays at [v0.1.11](https://github.com/maximilianoPizarro/rhdh-agent-sandbox/releases/tag/v0.1.11). On `maximilianopizarro5-dev`, pass `--set auth.keycloak.enabled=true` and `--set rhdh.openshift.clusterRouterBase=apps.rm2.thpm.p1.openshiftapps.com`. Do not use `--reuse-values` alone. Leave `secrets.maasRhdpApiKey` empty.

```bash
oc get secret litemaas-credentials -o yaml > /tmp/litemaas-backup.yaml || true
helm uninstall rhdh-agent -n "$(oc project -q)"
oc delete pvc data-rhdh-agent-sandbox-postgresql-0 --ignore-not-found
oc delete pvc -l app.kubernetes.io/name=developer-hub --ignore-not-found
helm dependency update
helm upgrade --install rhdh-agent . -n "$(oc project -q)" \
  --set secrets.modelApiKey="$(oc whoami -t)" \
  --set rhdh.openshift.clusterRouterBase=apps.<your-sandbox>.openshiftapps.com \
  --timeout 20m --wait=false
```

Golden Path Deployments and DevWorkspaces are not in the Helm release. If pods stay Pending, see [Troubleshooting](https://maximilianopizarro.github.io/rhdh-agent-sandbox/troubleshooting/).

## License

Apache-2.0 — see [LICENSE](LICENSE).
