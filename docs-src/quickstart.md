---
layout: default
title: Quickstart
permalink: /quickstart/
---


Chart **0.2.1** installs **Red Hat Developer Hub 2.1** (`appVersion` **2.1.0**, subchart `redhat-developer-hub` **2.1.0**). It does not install Developer Hub 1.x. A namespace that still runs chart 0.1.x (RHDH 1.10, PostgreSQL 15) needs a fresh install. See [Upgrade to 0.2.0](https://maximilianopizarro.github.io/rhdh-agent-sandbox/upgrade-0.2.0/).

Keycloak biometric login stays off unless you set `auth.keycloak.enabled=true`. Leave `secrets.maasRhdpApiKey` empty. The MaaS key belongs in the cluster Secret, not in a sample.

## Prerequisites

- `oc login` to Developer Sandbox
- Helm 3.14+
- **Quota budget:** chart baseline is about 1.5 CPU once `local-cpu` is included (1 CPU for the model). Leave headroom before a second model or DevSpaces. The model volume is a 1Gi emptyDir, not a PVC. Postgres uses a 1Gi PVC.

## Install

From the Helm repo:

```bash
helm repo add rhdh-agent https://maximilianopizarro.github.io/rhdh-agent-sandbox
helm repo update
export MODEL_API_KEY=$(oc whoami -t)
helm upgrade --install rhdh-agent rhdh-agent/rhdh-agent-sandbox --version 0.2.1 \
  -n "$(oc project -q)" \
  --set secrets.modelApiKey="$MODEL_API_KEY" \
  --set rhdh.openshift.clusterRouterBase=apps.<your-sandbox>.openshiftapps.com \
  --timeout 20m --wait=false
```

Or from a git clone of tag `v0.2.1`:

```bash
export MODEL_API_KEY=$(oc whoami -t)
helm dependency update
helm upgrade --install rhdh-agent . -n "$(oc project -q)" \
  --set secrets.modelApiKey="$MODEL_API_KEY" \
  --set rhdh.openshift.clusterRouterBase=apps.<your-sandbox>.openshiftapps.com \
  --timeout 20m --wait=false
```

OpenShift Console **Helm** form: set **Cluster Router Base** (required), OpenShift token, and LiteMaaS key. Leave Git revision empty to pin `v0.2.1`. Leave the MaaS API key empty.

## Published sandbox

Namespace `maximilianopizarro5-dev` on `apps.rm2.thpm.p1.openshiftapps.com` already uses Keycloak. Upgrade that namespace with the router base and Keycloak left on. Do not use `--reuse-values` alone.

```bash
helm repo update
helm upgrade --install rhdh-agent rhdh-agent/rhdh-agent-sandbox --version 0.2.1 \
  -n maximilianopizarro5-dev \
  --set rhdh.openshift.clusterRouterBase=apps.rm2.thpm.p1.openshiftapps.com \
  --set auth.keycloak.enabled=true \
  --timeout 20m --wait=false
```

## Verify

```bash
oc wait --for=condition=available deploy/rhdh-agent-developer-hub -n "$(oc project -q)" --timeout=600s
oc wait --for=condition=Ready inferenceservice/local-cpu -n "$(oc project -q)" --timeout=600s
```

Open the Developer Hub route and sign in as **Guest**. Intelligent Assistant is at `/intelligent-assistant`. The default model is **local-cpu**.

## Next steps

- Hub → **Create** → **Deploy CPU model (OpenShift AI)** or **Deploy Agent (Golden Path)**
- DevSpaces workspaces are created **stopped** — start from Dev Spaces after Create
- Open the new Component → **Topology** and **Documentation**

## Reinstall from zero

`helm uninstall` runs a **pre-delete hook** that removes Golden Path workloads, pending catalog ConfigMaps, and chart PVCs (keeps `litemaas-credentials`).

```bash
helm uninstall rhdh-agent -n "$(oc project -q)"
oc delete pvc data-rhdh-agent-sandbox-postgresql-0 --ignore-not-found
oc delete pvc -l app.kubernetes.io/name=developer-hub --ignore-not-found
helm repo update
export MODEL_API_KEY=$(oc whoami -t)
helm upgrade --install rhdh-agent rhdh-agent/rhdh-agent-sandbox --version 0.2.1 \
  -n "$(oc project -q)" \
  --set secrets.modelApiKey="$MODEL_API_KEY" \
  --set rhdh.openshift.clusterRouterBase=apps.<your-sandbox>.openshiftapps.com \
  --timeout 20m --wait=false
```

Reinstalling namespace `maximilianopizarro5-dev` uses the published sandbox command above, including `--set auth.keycloak.enabled=true` and router base `apps.rm2.thpm.p1.openshiftapps.com`. Do not use `--reuse-values` alone. Leave `secrets.maasRhdpApiKey` empty.
