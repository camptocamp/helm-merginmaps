# helm-merginmaps - Chart documentation

## Table of contents

- [helm-merginmaps - Chart documentation](#helm-merginmaps---chart-documentation)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
  - [Base chart: custom-pod (helm-application)](#base-chart-custom-pod-helm-application)
    - [What the base chart gives you](#what-the-base-chart-gives-you)
    - [Naming convention (critical)](#naming-convention-critical)
  - [Values reference](#values-reference)
    - [Top-level keys](#top-level-keys)
    - [envVariables (Mergin server environment)](#envvariables-mergin-server-environment)
    - [frontend sub-chart](#frontend-sub-chart)
    - [server sub-chart](#server-sub-chart)
  - [Custom templates](#custom-templates)
    - [templates/pvc.yaml](#templatespvcyaml)
    - [templates/nginx-cm.yaml](#templatesnginx-cmyaml)
  - [Known limitations and gotchas](#known-limitations-and-gotchas)
  - [Local development and checks](#local-development-and-checks)
  - [Release and versioning caveat](#release-and-versioning-caveat)
    - [Updating the Mergin images](#updating-the-mergin-images)
    - [Updating the base chart (custom-pod)](#updating-the-base-chart-custom-pod)

This document is the handover reference for the maintainers of the `merginmaps` Helm chart. It explains what the chart does, how it is built, how it is released, and the maintenance pitfalls to be aware of.

## Overview

**Repository:** <https://github.com/camptocamp/helm-merginmaps>
**Chart name:** `merginmaps`
**Chart version:** `0.5.0` (see [Release and versioning caveat](#release-and-versioning-caveat)).
**Application:** [MerginMaps](https://merginmaps.com/) Community Edition (upstream: <https://github.com/MerginMaps/mergin>).
**Images:** `lutraconsulting/merginmaps-backend` and `lutraconsulting/merginmaps-frontend`, pinned to the same tag (default `2025.7.3`, client projects set their own; see the [versions table](../README.md#versions)).

The chart deploys a Mergin Maps server composed of four containers grouped in two Deployments, plus a shared PersistentVolumeClaim and an nginx configuration:

```
Deployment frontend (nginx)
  container: frontend (merginmaps-frontend:<tag>)
    - serves the SPA on :8080, and the admin SPA on /admin
    - proxies /v1, /v2, /app, /ping, /config to the server Service
      target: http://<release>-server-server:5000
    - mounts the shared PVC at /data (serves /download/ with X-Accel)

Deployment server
  container: server-gunicorn (merginmaps-backend:<tag>)
  container: celery-beat     (same image)
  container: celery-worker   (same image)
  server-gunicorn and celery-worker mount the shared PVC at /data (celery-beat only schedules the tasks)
```

Both Deployments, their Services, and all the pod plumbing are produced by the base chart `custom-pod`. The chart itself only adds the PVC, the nginx ConfigMap, and the values that describe the workloads.

## Base chart: custom-pod (helm-application)

The chart is not written from scratch. It declares the Camptocamp base chart `custom-pod` twice, as a Helm dependency with two aliases:

```yaml
# Chart.yaml
dependencies:
  - name: custom-pod
    repository: https://camptocamp.github.io/helm-application
    version: 2.7.1
    alias: frontend
  - name: custom-pod
    repository: https://camptocamp.github.io/helm-application
    version: 2.7.1
    alias: server
```

The upstream base-chart family lives in [`camptocamp/helm-application`](https://github.com/camptocamp/helm-application) (`custom-pod` is the lighter sibling of the `application` chart). `custom-pod` itself depends on the library chart [`camptocamp/helm-common`](https://github.com/camptocamp/helm-common) (pinned to `2.0.1` in `custom-pod` 2.7.1).

Repository link: github.com/camptocamp/helm-application/

### What the base chart gives you

For each alias, the base chart renders a full set of resources from the `values.<alias>.services.<name>` map. Supported resource kinds include Deployment, StatefulSet, Service, Ingress, ConfigMap, Secret, ExternalSecret, docker-registry image pull secret, PodMonitor, PDB, ServiceAccount, Job, and CronJob. All the shared template functions are namespaced `common.*` (from `helm-common`): `common.fullname`, `common.labels`, `common.podConfig`, `common.containerConfig`, `common.metadata`, and so on.

The two aliases therefore render two independent sub-charts with the same base logic, differing only by their values (see [Values reference](#values-reference)).

### Naming convention (critical)

Resource names follow `common.fullname`:

- Without `fullnameOverride` on the sub-chart: `<releaseName>-<chartName>-<serviceName>` (truncated to 63 chars; release truncated to 20 by default).
- With `fullnameOverride`: `<fullnameOverride>-<serviceName>`.

In this chart the sub-chart "chart name" is the alias, so a release named `merginmaps` produces:

| Resource            | Name                          |
| ------------------- | ----------------------------- |
| frontend Deployment | `<release>-frontend-frontend` |
| server Deployment   | `<release>-server-server`     |
| frontend Service    | `<release>-frontend-frontend` |
| server Service      | `<release>-server-server`     |

The nginx ConfigMap hard-codes the upstream target as `{{ $.Release.Name }}-server-server:5000` (see [Custom templates](#custom-templates)). This is consistent as long as the sub-charts do not set their own `fullnameOverride` and the release name matches expectations. If you ever set `fullnameOverride` on the `server` sub-chart, the proxy target will break.

## Values reference

The full file is `values.yaml`. The top of the file defines YAML anchors that are reused inside both sub-charts. This is why top-level keys like `ingress`, `backendImage`, `frontendImage`, `envVariables`, and `celeryEnvVariables` look "global" but are only anchor definitions.

### Top-level keys

| Key                           | Default                                                    | Purpose                                                            |
| ----------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------ |
| `ingress` / `ingress-test`    | `{}`                                                       | Anchor used by both sub-charts (empty = disabled).                 |
| `backendImage`                | repo `lutraconsulting/merginmaps-backend`, tag `2025.7.3`  | Anchor for the server containers.                                  |
| `frontendImage`               | repo `lutraconsulting/merginmaps-frontend`, tag `2025.7.3` | Anchor for the frontend container.                                 |
| `envVariables`                | see [below](#envvariables-mergin-server-environment)       | Anchor for the Mergin server environment.                          |
| `celeryEnvVariables`          | `GEVENT_WORKER=false`, `NO_MONKEY_PATCH=true`              | Anchor merged into the celery containers.                          |
| `global.image.pullPolicy`     | `Always`                                                   | Passed down to all containers.                                     |
| `global.revisionHistoryLimit` | `3` (base default)                                         | Overridable per deployment (the client projects set `0`).          |
| `fullnameOverride`            | `{}` (empty dict, odd but harmless)                        | Used by the custom templates only (PVC and nginx ConfigMap names). |
| `pvc.storageClass`            | `azurefile-csi-nobrl`                                      | Azure Files CSI storage class (RWX).                               |
| `pvc.size`                    | `200Gi`                                                    | Shared data volume size.                                           |
| `pvc.accessModes`             | `[ReadWriteMany]`                                          | Must stay RWX (shared by 4 pods).                                  |

### envVariables (Mergin server environment)

Defaults (all rendered as string values):

| Variable                 | Default                 | Meaning                                                                                 |
| ------------------------ | ----------------------- | --------------------------------------------------------------------------------------- |
| `COLLECT_STATISTICS`     | `false`                 | Telemetry collection.                                                                   |
| `DEFAULT_STORAGE_SIZE`   | `100000000`             | Default per-workspace quota (bytes).                                                    |
| `DIAGNOSTIC_LOGS_DIR`    | `/data/diagnostic_logs` | Diagnostic logs sent by the clients (the image default is not writable).                |
| `FLASK_APP`              | `application`           | Flask application of the CLI (`flask db ...`, `flask user ...`).                        |
| `GEODIFF_LOGGER_LEVEL`   | `2`                     | Geodiff logging verbosity.                                                              |
| `GLOBAL_READ`            | `false`                 | Allow anonymous read.                                                                   |
| `GLOBAL_WRITE`           | `false`                 | Allow anonymous write (client projects often override to `true`).                       |
| `GLOBAL_STORAGE`         | `210748364800`          | Global quota (bytes, roughly 196 GiB). Must fit the PVC.                                |
| `GLOBAL_WORKSPACE`       | `mergin`                | Default global workspace name.                                                          |
| `LOCAL_PROJECTS`         | `/data`                 | Where project data lives (the shared PVC).                                              |
| `MAINTENANCE_FILE`       | `/data/MAINTENANCE`     | Presence of this file puts the server in maintenance mode.                              |
| `MAX_CHUNK_SIZE`         | `10485760`              | Max upload chunk size (bytes).                                                          |
| `MAIL_SUPPRESS_SEND`     | `1`                     | Disables email sending by default. Client projects override it with real SMTP settings. |
| `PORT`                   | `5000`                  | Gunicorn listen port (matches the server Service).                                      |
| `TEMP_DIR`               | `/data/tmp`             | Temp dir on the shared volume.                                                          |
| `USER_SELF_REGISTRATION` | `1`                     | Allow self-registration.                                                                |
| `USE_X_ACCEL`            | `true`                  | Use nginx X-Accel for file downloads.                                                   |

`VERSION` is not set: the server reads its version from the image. Setting it would override the version reported to the clients.

### frontend sub-chart

- `frontend.ingress`: disabled by default. Carries the standard annotations (`cert-manager.io/cluster-issuer: letsencrypt-prod`, `ssl-redirect`, traefik websecure/tls) used by client projects when enabled.
- `frontend.services.frontend`:
  - `replicaCount: 1`
  - `podLabels.team: gmf`
  - `service`: ClusterIP, `servicePort: 8080`, port `http` 8080
  - container `frontend`:
    - image from `frontendImage`
    - readinessProbe `httpGet /ping` on port `http`
    - resources: limits 500m/512Mi, requests 100m/128Mi
    - volumeMounts: `/data` mapped to `datadir` (PVC), `/etc/nginx/conf.d` mapped to `nginx-conf` (ConfigMap)
  - `volumes.datadir` points to PVC `merginmaps-data`
  - `volumes.nginx-conf` points to ConfigMap `merginmaps-nginx-conf`

> Note: the PVC and ConfigMap names are hard-coded in these volume definitions. They match the custom templates' output name `<fullnameOverride|release>-data` and `<fullnameOverride|release>-nginx-conf`. Any client that sets `fullnameOverride` must therefore also override these two names in its values (the Demo project uses `merginmap`).

### server sub-chart

- `server.podSecurityContext`: `runAsNonRoot: true`, `runAsUser/Group/fsGroup: 901`, `fsGroupChangePolicy: OnRootMismatch` (the image's expected UID).
- `server.services.server`:
  - `replicaCount: 1`, `podLabels.team: gmf`
  - `service`: ClusterIP, `servicePort: 5000`, port `http` 5000
  - container `server-gunicorn`:
    - `command: gunicorn --config config.py application:application`
    - env = `envVariables` + `GEVENT_WORKER=true` (gevent worker class)
    - readinessProbe `httpGet /ping` port 5000
    - livenessProbe disabled (see [Known limitations and gotchas](#known-limitations-and-gotchas))
    - resources: requests 100m/128Mi, limits 1 CPU / 2Gi
    - mounts `/data`
  - container `celery-beat`:
    - `command: celery -A application.celery beat --loglevel info`
    - env = `envVariables` + `celeryEnvVariables`
    - livenessProbe: `celery inspect ping -d celery@$(hostname) --timeout 10 | grep -q OK`
    - resources: requests 100m/128Mi, limits 500m/512Mi
  - container `celery-worker`:
    - `command: celery -A application.celery worker --loglevel info`
    - env = `envVariables` + `celeryEnvVariables`
    - same livenessProbe and resources as celery-beat
    - mounts `/data` (cleans `TEMP_DIR`, removes the deleted projects, prepares the projects zip archives in `PROJECTS_ARCHIVES_DIR`)
  - `volumes.datadir` points to PVC `merginmaps-data`

## Custom templates

The chart defines only two templates of its own (no `_helpers.tpl`).

### templates/pvc.yaml

Creates the shared volume used by the `frontend`, `server-gunicorn` and `celery-worker` containers:

```yaml
name: {{ $.Values.fullnameOverride | default $.Release.Name }}-data
spec:
  storageClassName: {{ $.Values.pvc.storageClass }}   # azurefile-csi-nobrl
  accessModes: [ReadWriteMany]
  resources.requests.storage: {{ $.Values.pvc.size }} # 200Gi
```

These containers mount this PVC at `/data`. The frontend needs it so nginx can serve `/download/` via X-Accel from the same files the server and the worker write.

> Before `0.5.1`, `celery-worker` didn't mount the PVC: the nightly clean up of `TEMP_DIR` (`/data/tmp`) failed and the directory grew, and since MerginMaps `2025.5.0` the projects zip archives prepared by the worker can't be served.

### templates/nginx-cm.yaml

ConfigMap `<fullnameOverride|release>-nginx-conf` containing the frontend nginx `default.conf`. It is mounted at `/etc/nginx/conf.d` in the frontend container. Behavior:

| Location                             | Action                                                                                    |
| ------------------------------------ | ----------------------------------------------------------------------------------------- |
| `/`                                  | Serves the SPA from `/usr/share/nginx/html/app/` with a `try_files` fallback.             |
| `~ /app/projects/([^/]+)/download`   | Proxies to `<release>-server-server:5000` with buffering disabled (project zip download). |
| `~ ^/(v1/\|v2/\|app/\|ping\|config)` | Proxies to `<release>-server-server:5000`.                                                |
| `~ ^/admin($\|/)`                    | Serves the admin SPA from `/usr/share/nginx/html`.                                        |
| `/download/`                         | `internal`; `alias /data/` (X-Accel file serving from the shared PVC).                    |

It also sets `client_max_body_size 4G` globally, and hides the `X-Trace-Id` response header of the server.

The configuration follows the upstream `deployment/common/nginx.conf` of the supported MerginMaps versions (see the [versions table](../README.md#versions)).

## Known limitations and gotchas

1. **Gunicorn livenessProbe is disabled.** The default server image has no `curl`, so the probe is commented out with a `FIXME` in `values.yaml`. The container only restarts on readiness failure. The Demo client overrides it with a `curl`-based probe because its image ships curl.
2. **The nginx proxy target is hard-coded** to `<release>-server-server:5000`. Setting `fullnameOverride` on the `server` sub-chart (not the parent) would silently break proxying.
3. **`GLOBAL_STORAGE` (default 210748364800, roughly 196 GiB) must fit the PVC** (default 200Gi). If you shrink the PVC, shrink `GLOBAL_STORAGE` too (the Demo project sets both to 8Gi).
4. **No migration or init Jobs are defined.** Database schema migrations are not run at startup: they must be run manually (`flask db upgrade`) as described in the [upstream upgrade guide](https://merginmaps.com/docs/server/upgrade/). There is no backup CronJob either; backups are out of chart scope.

## Local development and checks

```bash
# Validate the chart against both sub-chart schemas
helm dependency update .
helm lint .
helm template merginmaps .           # render a release named "merginmaps"
helm template myrel . --set pvc.size=8Gi
```

## Release and versioning caveat

CI (`.github/workflows/main.yaml`) runs on push on `master`, on tags and on PR, against a Helm matrix (`latest` + `3.11.0`):

1. `helm dependency update .`
2. `helm lint .`
3. `helm template merginmaps .`

Then the `publish` job, when all the matrix jobs succeed, runs [tag-publish](https://github.com/camptocamp/tag-publish) (`.github/publish.yaml`, dependencies locked in `.github/publish/`) with the `GITHUB_TOKEN` only. On a tag, it publishes the chart with the tag as version.

The chart is published as a classic Helm chart repository on GitHub Pages (`gh-pages` branch):

```
helm repo add merginmaps https://camptocamp.github.io/helm-merginmaps/
helm repo update
helm search repo merginmaps
```

> **Versioning policy:** the tags `0.3.0` to `0.4.1` were cut without bumping `Chart.yaml` (it said `0.2.9`). Since `0.5.0`, `Chart.yaml` is bumped in lockstep with the tag.

A new chart release is only needed when the chart templates or defaults must change for a new MerginMaps version (for example the nginx configuration). The client projects set the MerginMaps version with the image tags, and the [versions table](../README.md#versions) gives the MerginMaps versions supported by each chart version.

### Updating the Mergin images

1. Read the [upstream upgrade guide](https://merginmaps.com/docs/server/upgrade/) and compare the upstream `deployment/common/nginx.conf` and `.prod.env` with the chart.
2. If nothing changes in the chart, only add the version to the [versions table](../README.md#versions).
3. Otherwise, change the chart, bump the `tag` in the `backendImage` and `frontendImage` anchors (in `values.yaml`), bump `Chart.yaml`, and add a line to the versions table.
4. Run `helm lint` and `helm template` locally, then push. CI validates and publishes.

### Updating the base chart (custom-pod)

1. Change the `version:` of both dependencies in `Chart.yaml` (they must stay in sync).
2. Run `helm dependency update .` and commit the refreshed `charts/custom-pod-<ver>.tgz`.
3. Diff the rendered output (`helm template`) before merging. Base-chart minor releases can change naming/truncation defaults (`releaseTrunc`, `nameTrunc`), schema keys, or probe defaults that affect this chart.
