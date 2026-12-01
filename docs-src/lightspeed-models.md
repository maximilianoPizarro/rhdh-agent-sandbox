---
title: Lightspeed and models
---

# Lightspeed and models

> **Chart 0.2.1 / Developer Hub 2.1.0:** Default model is in-namespace InferenceService `local-cpu` (llama.cpp), exposed as LiteLLM alias `local-cpu`. **Deploy CPU model** registers another alias with the model name. Shared `sandbox-shared-models` granite/qwen are not configured. Intelligent Assistant is at `/intelligent-assistant`. Keycloak biometric login stays off unless `auth.keycloak.enabled` is true.


## Model aliases

LiteLLM exposes OpenAI-compatible endpoints:

| LiteLLM alias | Upstream | Tools |
|---|---|---|
| `local-cpu` | In-namespace InferenceService `local-cpu` (llama.cpp). Default | Dropped (chat-only) |
| `<model name>` | InferenceService from **Deploy CPU model**. Alias equals the catalog name | Dropped (chat-only) |
| `litemaas-qwen` | LiteMaaS `Qwen3.6-35B-A3B` | **ON** (function calling) |
| `deepseek-r1-qwen-14b` | Red Hat MaaS `openai/deepseek-r1-distill-qwen-14b` | **ON** (function calling). `secrets.maasRhdpApiKey` stays empty in git |

Intelligent Assistant lists **`vllm/local-cpu`**, **`vllm/litemaas-qwen`**, and **`vllm/deepseek-r1-qwen-14b`**. Use `litemaas-qwen` for tool demos. See the [Hub tool calling journey]({{ '/tool-calling-journey/' | relative_url }}).

## How Hub Lightspeed is wired

1. **Secret** `rhdh-agent-sandbox-secrets` (mounted into `lightspeed-core` via `envFrom`):

   | Key | Value |
   |---|---|
   | `ENABLE_VLLM` | `true` |
   | `VLLM_URL` | `http://rhdh-agent-sandbox-litellm:4000/v1` |
   | `VLLM_API_KEY` | LiteLLM master key |
   | `VLLM_TLS_VERIFY` | `false` |

2. **Do not set `ENABLE_OPENAI`**. That provider targets api.openai.com and will break model refresh with a 401 on a LiteLLM-shaped key.

3. **appConfig** (`values.yaml` → `rhdh.upstream.backstage.appConfig.intelligent-assistant`):

   - `servers`: `vllm/local-cpu`, `vllm/litemaas-qwen`, `vllm/deepseek-r1-qwen-14b` → LiteLLM Service URL
   - `mcpServers`: `mcp-integration-tools` with `${MCP_TOKEN}`  

4. **lightspeed-stack** ConfigMap (chart) points MCP integration tools at `http://localhost:7007/api/mcp-actions/v1`.

> **Note: Guest users never paste tokens**
>
> Operators refresh `model-api-key`. Guests only use the Hub UI.

## LiteLLM behaviour on Sandbox

`local-cpu` and Deploy CPU model aliases drop tool parameters. For those aliases the chart sets:

- `supports_function_calling: false`
- `additional_drop_params` for `tool_choice` / `tools` / …

Without that, Lightspeed returns HTTP 200 with an empty stream and `Error while obtaining answer` in `lightspeed-core` logs.

For **tool calling** in Intelligent Assistant, use **`litemaas-qwen`**. On the OpenShift Console Helm form, paste the LiteMaaS bearer into **LiteMaaS API key (tool calling)** (`secrets.litemaasApiKey`). The chart stores it in Secret `litemaas-credentials` (key `api-key`) and mounts it as `LITEMAAS_API_KEY` into LiteLLM — never commit the key to git. Leave `secrets.maasRhdpApiKey` empty. Upgrades with an empty form field keep the live Secret.

## DevSpaces Continue

The chart creates Secret **`rhdh-agent-sandbox-continue`** with `LITELLM_API_BASE`, `LITELLM_API_KEY`, and `HUB_MCP_URL`. Devfile `wire-continue` writes Continue **2.x** `~/.continue/config.yaml` (models `local-cpu` and `litemaas-qwen`, plus `red-hat-security` and `hub-mcp-actions`). See [DevSpaces AI]({{ '/devspaces-ai/' | relative_url }}).

## Refresh model token (~24h)

```bash
oc patch secret/rhdh-agent-sandbox-secrets --type=merge \
  -p "{\"stringData\":{\"model-api-key\":\"$(oc whoami -t)\"}}"
oc rollout restart deploy/rhdh-agent-sandbox-litellm
```

## Test from your laptop

```bash
ROUTE=$(oc get route -l app.kubernetes.io/component=litellm -o jsonpath='{.items[0].spec.host}')
KEY=$(oc get secret rhdh-agent-sandbox-secrets -o jsonpath='{.data.litellm-master-key}' | base64 -d)

curl -sk "https://${ROUTE}/v1/models" -H "Authorization: Bearer ${KEY}"

curl -sk "https://${ROUTE}/v1/chat/completions" \
  -H "Authorization: Bearer ${KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"local-cpu","messages":[{"role":"user","content":"Say hi"}],"max_tokens":16}'
```

Full checklist: [Verify the install]({{ '/verify/' | relative_url }}).
