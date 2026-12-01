---
layout: home
title: Agent-friendly Developer Hub
permalink: /
---


**No cluster?** Start with the [interactive Arcade demo]({{ '/demo-script/' | relative_url }}) — click through the full Sandbox journey in your browser.

![Install overview]({{ '/assets/diagrams/install-one-command.png' | relative_url }})

This demo deploys **Red Hat Developer Hub 2.1** (appVersion and subchart **2.1.0**, chart **0.2.1**) with Intelligent Assistant, an in-namespace CPU model, LiteLLM, Golden Paths, and DevSpaces AI on **OpenShift Developer Sandbox**. It does not install Developer Hub 1.x. Chart 0.1.11 remains the frozen RHDH 1.10.3 line.

## Who is this for?

| Identity | What you do |
|----------|-------------|
| **Hub Guest** | Browse catalog, run Golden Paths, use Intelligent Assistant — no OpenShift token |
| **Sandbox user (`oc`)** | Install the chart, refresh tokens, open DevSpaces workspaces |

## What you get

- **Developer Hub 2.1.0** — catalog, scaffolder, TechDocs, Topology, Scorecard, Intelligent Assistant. The chart and the Hub Deployment use the official Developer Hub icon.
- **local-cpu** — llama.cpp InferenceService in the namespace, exposed through LiteLLM alias `local-cpu`
- **LiteLLM** — default alias `local-cpu`. **Deploy CPU model** registers another alias, named like the model, that agents can call. Optional LiteMaaS for tool calling. `secrets.maasRhdpApiKey` stays empty in git.
- **MCP Actions** — Software Catalog and TechDocs tools on the Hub route `/api/mcp-actions/v1`
- **Golden Paths** — Deploy Agent, DevSpaces AI, and AI Service select a catalog model and include a default agent specification. Deploy / Remove CPU model.
- **Devfile catalog** — Components for public repositories that ship a root `devfile.yaml`, each with **Open in Dev Spaces**
- **Keycloak biometric login** — off unless `auth.keycloak.enabled` is true

## Recommended path

1. [Quickstart]({{ '/quickstart/' | relative_url }}) — Helm install
2. [Golden Paths]({{ '/golden-paths/' | relative_url }}) — create an agent
3. [Demo script]({{ '/demo-script/' | relative_url }}) — 10-minute walkthrough
4. [Arcade demo](https://app.arcade.software/share/TpWOUs1YMUqwoA0OxnzS) — click-through recording of the full Sandbox journey

See [Architecture]({{ '/architecture/' | relative_url }}) for tokens, networking, and component map.
