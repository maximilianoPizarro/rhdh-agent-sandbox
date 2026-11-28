# Agent-friendly Developer Hub on Developer Sandbox

**No cluster?** Start with the [interactive Arcade demo](demo-script.md) — click through the full Sandbox journey in your browser.

![Install overview](assets/install-one-command.png)

This demo deploys **Red Hat Developer Hub 2.1** (chart 0.2.0) with Intelligent Assistant, an in-namespace CPU model, LiteLLM, Golden Paths, and DevSpaces AI on **OpenShift Developer Sandbox**. Chart 0.1.11 remains the frozen RHDH 1.10.3 line.

## Who is this for?

| Identity | What you do |
|----------|-------------|
| **Hub Guest** | Browse catalog, run Golden Paths, use Intelligent Assistant — no OpenShift token |
| **Sandbox user (`oc`)** | Install the chart, refresh tokens, open DevSpaces workspaces |

## What you get

- **Developer Hub 2.1** — catalog, scaffolder, TechDocs, Topology, Scorecard, Intelligent Assistant
- **local-cpu** — llama.cpp InferenceService in the namespace, exposed through LiteLLM
- **LiteLLM** — default alias `local-cpu`; optional LiteMaaS for tool calling
- **Golden Paths** — Deploy Agent, DevSpaces AI, AI Service, Deploy / Remove CPU model

## Recommended path

1. [Quickstart](quickstart.md) — Helm install
2. [Golden Paths](golden-paths.md) — create an agent
3. [Demo script](demo-script.md) — 10-minute walkthrough
4. [Arcade demo](https://app.arcade.software/share/TpWOUs1YMUqwoA0OxnzS) — click-through recording of the full Sandbox journey

See [Architecture](architecture.md) for tokens, networking, and component map.
