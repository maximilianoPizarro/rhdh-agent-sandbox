---
layout: default
title: Architecture
permalink: /architecture/
---


![Architecture overview]({{ '/assets/diagrams/architecture-overview.png' | relative_url }})

## Components

| Component | Delivery | Network |
|-----------|----------|---------|
| Red Hat Developer Hub 2.1.0 | Helm subchart `redhat-developer-hub` | Route `*-developer-hub`. Official Developer Hub icon |
| LiteLLM | Chart Deployment | ClusterIP + Route. Alias `local-cpu`; Deploy CPU model adds aliases |
| MCP Actions | Hub dynamic plugin | `/api/mcp-actions/v1` (catalog and TechDocs) |
| OpenShift MCP | Subchart, ClusterIP | `:8080` |
| Kubernetes MCP | Off (`mcp.kubernetes.enabled` is false) | Not deployed |
| Keycloak biometric login | Subchart `rhbk-neuroface` | Only when `auth.keycloak.enabled` is true |
| Public Devfile components | Catalog ConfigMap | **Open in Dev Spaces** on each Component |
| agent-applier | Chart Deployment | Polls catalog → builds agents and model aliases |
| AI catalog | ConfigMap | `/opt/app-root/src/catalog` |

## Inference path

```text
Guest → Intelligent Assistant → LiteLLM → local-cpu
Tool calling → LiteLLM alias litemaas-qwen (optional) and MCP Actions
```

## Tokens

| Secret key | Consumer | Refresh |
|------------|----------|---------|
| `model-api-key` | Optional LiteLLM token for shared models | `oc whoami -t` (~24h) |
| `litellm-master-key` | Intelligent Assistant, Continue | Chart-generated |
| `mcp-token` | MCP Actions, applier | Chart-generated |

## Golden Path flow

![Golden Path]({{ '/assets/diagrams/golden-path-deploy-agent.png' | relative_url }})

1. Scaffolder registers Component (`catalog:register-entity` via pending ConfigMap)
2. agent-applier creates BuildConfig + Deployment
3. Hub shows **Topology** (Kubernetes plugin) and **TechDocs** for the agent

![Agent Topology tab]({{ '/assets/diagrams/agent-topology-preview.png' | relative_url }})

## MCP tools flow

![MCP tools flow]({{ '/assets/diagrams/mcp-tools-flow.png' | relative_url }})

## Skills ↔ MCP APIs

![Skills catalog map]({{ '/assets/diagrams/skills-catalog-map.png' | relative_url }})
