---
layout: default
title: Golden Paths
permalink: /golden-paths/
---


Self-service templates ship with this chart:

## Deploy Agent

Generate a real LangGraph / LangChain.js / LangChain4j agent, BuildConfig-compile, and deploy without git push.

- Registers a catalog Component with `managed-agent=true` and `build=true`
- **Model** is a catalog picker (`spec.type: model`). `local-cpu` ships with the chart. Deploy CPU model adds entries.
- The form includes a default agent specification you can edit before you run it
- agentSpec may include colons (chart 0.1.11 quotes catalog YAML so Verify does not time out)
- agent-applier builds from chart skeleton sources
- Component page: **Topology** + per-agent **Documentation**
- Topology is empty until the BuildConfig finishes and the Deployment exists (no git push)

## DevSpaces AI Workspace

Creates a started DevWorkspace with Continue → LiteLLM for the selected language. The model list is the same catalog picker (`local-cpu` by default).

## AI Service with MCP wiring

Deploys a small HTTP service that calls the selected catalog model through LiteLLM, with `/mcp/smoke` for OpenShift MCP.

## Deploy CPU model / Remove CPU model

Creates one extra llama.cpp InferenceService besides the chart model `local-cpu`. The form lists GGUF files that fit a 1Gi emptyDir, 1 CPU, and 2Gi/3Gi memory, and a disabled list of files that do not. Sandbox GPU quota is 0. The agent-applier registers a LiteLLM alias with the same name as the model so later Golden Paths can select it.

Remove drops that model from the registered catalog. The agent-applier then deletes the InferenceService, ServingRuntime, route, and catalog component. `local-cpu` stays.

![Deploy Agent]({{ '/assets/diagrams/golden-path-deploy-agent.png' | relative_url }})

Run from Hub → **Create** → pick a template → follow the task log.

See the [Arcade demo](https://app.arcade.software/share/TpWOUs1YMUqwoA0OxnzS) for an end-to-end click-through of Helm install, Deploy Agent, Intelligent Assistant, and DevSpaces Security MCP.
