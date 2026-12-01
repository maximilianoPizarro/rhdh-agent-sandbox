---
title: AI capabilities
---

# AI capabilities

What this Sandbox chart demonstrates **today** (Guest Hub + DevSpaces AI).

## Capability map

| Capability | Delivery |
|---|---|
| Multi-model chat | Intelligent Assistant → LiteLLM → `local-cpu` (default). Optional `litemaas-qwen` and `deepseek-r1-qwen-14b` |
| In-Hub MCP | MCP Actions at `/api/mcp-actions/v1` (catalog and TechDocs tools) |
| Knowledge in Hub | TechDocs + catalog entities |
| Saved prompts | Catalog `Resource` (`type: prompt`) + `docs/prompts/` in scaffolds |
| Skills | Catalog `Resource` (`type: skill`) + `.continue/skills/` in scaffolds |
| MCP tools from Hub | mcp-actions-backend + software-catalog / TechDocs MCP extras |
| OpenShift MCP | ClusterIP subchart. Kubernetes MCP stays off (`mcp.kubernetes.enabled` is false) |
| MCP discovery | Catalog `Resource` (`type: mcp-server`) in ConfigMap |
| Agent-friendly IDE | Devfile + Continue → LiteLLM Route in DevSpaces |
| Golden Path agents | Deploy Agent, DevSpaces, and AI Service select a catalog model and include a default agent specification |
| CPU model alias | Deploy CPU model registers a LiteLLM alias with the model name |
| Devfile catalog | Public Devfile repositories with **Open in Dev Spaces** |
| DevSpaces workspace | DevSpaces template → agent-applier creates started DevWorkspace + Continue |
| AI Service + MCP | AI Service template → Deployment with <code>/mcp/smoke</code> wiring |

## Community AI plugins (Backstage)

These are real [Backstage community plugins](https://backstage.io/plugins) loaded as Developer Hub **2.1** dynamic plugins (Backstage 1.54.9) from `ghcr.io/redhat-developer/rhdh-plugin-export-overlays` (source: [backstage/community-plugins](https://github.com/backstage/community-plugins) / Backstage core).

| Plugin | OCI package (tag) | Role |
|---|---|---|
| MCP Actions Backend | `backstage-plugin-mcp-actions-backend:bs_1.54.9__0.2.1` | Streamable HTTP MCP server at `/api/mcp-actions/v1` |
| Software Catalog MCP extras | `…software-catalog-mcp-extras:bs_1.54.9__0.2.5` | Catalog tools for MCP Actions |
| TechDocs MCP extras | `…techdocs-mcp-extras:bs_1.54.9__0.2.6` | TechDocs tools for MCP Actions |

After install, open **Intelligent Assistant** at `/intelligent-assistant`. External MCP clients (Cursor, Continue) call `https://<hub-route>/api/mcp-actions/v1` with the `mcp-token` from the chart secret. The MCP Chat sidebar plugin is not installed (`hub.plugins.mcpChat` is false).

### Tool calling

| Model | Tools | Where |
|---|---|---|
| `local-cpu` and Deploy CPU model aliases | Dropped by LiteLLM (chat-only) | Default Hub chat |
| `litemaas-qwen` (LiteMaaS Qwen3.6-35B-A3B) | ON | Intelligent Assistant tool demos — see [Hub tool calling journey]({{ '/tool-calling-journey/' | relative_url }}) |
| `deepseek-r1-qwen-14b` | ON | Intelligent Assistant. Leave `secrets.maasRhdpApiKey` empty in git |
| OpenClaw + LiteMaaS | ON | [OpenClaw journey]({{ '/openclaw-journey/' | relative_url }}) |

Store the LiteMaaS key only in Secret `litemaas-credentials` (never in git). Leave `secrets.maasRhdpApiKey` empty in every sample.

### Evaluated and not included

| Plugin | Why skipped |
|---|---|
| MCP Chat | `hub.plugins.mcpChat` is false on Developer Hub 2.1. Intelligent Assistant replaces that tab |
| Agent Forge | Inactive in the plugin directory; needs external CAIPE platform |
| Roadie RAG AI | Reference-only; needs PGVector and is minimally maintained |
| AWS Generative AI | Experimental; LangGraph + Bedrock dependency chain |

## Discover in Catalog (Guest)

1. Sign in as **Guest**.  
2. Open **Catalog**.  
3. Filter by tags or types:

| Filter | What you should see |
|---|---|
| tag `mcp` / type `mcp-server` | OpenShift and Kubernetes MCP entities |
| tag `skill` / type `skill` | e.g. DevSpaces AI, OpenShift MCP, Lightspeed RAG |
| tag `prompt` / type `prompt` | Triage namespace, explain catalog, scaffold DevSpaces |
| Templates | Deploy Agent, DevSpaces AI Workspace, AI Service, Deploy / Remove CPU model |
| `spec.type: model` | `local-cpu` and models registered by Deploy CPU model |
| tag `devfile` | Public Devfile repositories with **Open in Dev Spaces** |
| tag `agent` | Golden-path agent Components you create via templates |
| Groups | `developers`, `guests` |

Entities are loaded from the **ConfigMap mount** (`/opt/app-root/src/catalog`), not from a live GitHub poll.

## Skills and prompts in repos

Software Templates and shared skeletons embed IDE assets:

| Path | Purpose |
|---|---|
| `.continue/config.json` | Models → LiteLLM |
| `.continue/skills/*/SKILL.md` | Agent skills for Continue |
| `docs/prompts/*.md` | Saved prompts aligned with catalog annotations |
| `devfile.yaml` | DevSpaces workspace definition |

Catalog annotations point at these stable paths so Hub and the IDE tell the same story.

## MCP scope

- Tools run with a ServiceAccount limited to the **user namespace**.  
- Cluster-scoped operations fail by design on Developer Sandbox.  
- Prefer list/get before mutate; Lightspeed system prompt reinforces that.

## What is not claimed

| Topic | Reality |
|---|---|
| Quay community packs | Optional OCI asset bundles for Continue/skills (not in the Hub image). **Not** loaded as RHDH dynamic plugins. |
| Cursor Remote SSH / proxy | Out of the primary demo path (see [optional note]({{ '/devspaces-cursor/' | relative_url }})). |
| Public MCP Routes | OpenShift/K8s MCP stay ClusterIP; Hub MCP Actions is on the Hub Route (token-gated). |
| RBAC / `permission.enabled: true` | Off for Guest demo. |
