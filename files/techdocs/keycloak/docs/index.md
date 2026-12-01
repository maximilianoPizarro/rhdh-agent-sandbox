# Keycloak and NeuroFace

These components are registered only when `auth.keycloak.enabled` is true. The chart default is off.

## Upgrade this namespace

Namespace `maximilianopizarro5-dev` is the published sandbox. Pass the router base and leave Keycloak on. Do not use `--reuse-values` alone. Leave `secrets.maasRhdpApiKey` empty.

```bash
helm upgrade --install rhdh-agent . -n maximilianopizarro5-dev \
  --set rhdh.openshift.clusterRouterBase=apps.rm2.thpm.p1.openshiftapps.com \
  --set auth.keycloak.enabled=true
```

## Routes

| Service | Host pattern |
|---------|----------------|
| Red Hat build of Keycloak | `https://rhbk-neuroface-<namespace>.<cluster-router-base>` |
| NeuroFace | `https://neuroface-<namespace>.<cluster-router-base>` |

On this sandbox the hosts are `rhbk-neuroface-maximilianopizarro5-dev.apps.rm2.thpm.p1.openshiftapps.com` and `neuroface-maximilianopizarro5-dev.apps.rm2.thpm.p1.openshiftapps.com`. The catalog entity links use the release namespace and cluster router base.

## Sign-in

| Field | Value |
|-------|--------|
| Realm | `neuroface` |
| User | `desarrollador` |
| Password | `changeme` (chart default `auth.keycloak.user.password`) |
| Admin user | `admin` |
| Admin password | `admin` (chart default `rhbk-neuroface.admin`) |
| Face match threshold | 40 |

Sign-in needs a webcam enrollment. Enroll a face before the match is accepted. The Hub client secret is generated in the cluster and is not written here.

## Chat model

NeuroFace chat uses the in-namespace predictor `local-cpu` at `http://local-cpu-predictor:80/v1`. That InferenceService does not use an API key. Do not put a MaaS key or an `oc` token in this page.
