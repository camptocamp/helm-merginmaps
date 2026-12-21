# helm-merginmaps

Helm chart to deploy [MerginMaps](https://merginmaps.com/) on Kubernetes.

```bash
helm repo add merginmaps https://camptocamp.github.io/helm-merginmaps/
```

See the [chart documentation](docs/chart.md).

## Versions

The MerginMaps version is set by the image tags (`backendImage` and `frontendImage` anchors in the chart
default values, overridden in the client projects).

A chart version supports several MerginMaps versions: a new chart release is only made when the chart
must change for a new MerginMaps version.

| Chart   | MerginMaps   | Notes                                                                                                                                                                                                             |
| ------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0.4.x` | `≤ 2025.3.x` | Project zip download on `/v1/project/download/`, `VERSION` environment variable set by the chart.                                                                                                                 |
| `0.5.x` | `≥ 2025.5.0` | Project zip download on `/app/projects/{id}/download`, `DIAGNOSTIC_LOGS_DIR` on the data volume, tested up to `2026.11.1`. Use at least `0.5.1`: the worker mounts the data volume (zip archives, temp clean up). |

The upgrade of a MerginMaps server must go through all the steps of the
[upstream upgrade guide](https://merginmaps.com/docs/server/upgrade/) (database migrations, new settings).
When a step needs a new chart version, upgrade the chart and the image tags at the same time.
