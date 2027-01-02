---
description:
  "Progressive delivery: canary releases shifted through Gateway API routes and judged on Prometheus metrics."
---

# flagger

[Flagger](https://docs.flagger.app/) automates progressive delivery. For each `Canary` resource it shifts traffic to a
new version of a workload step by step, measures the result, and promotes or rolls back. Here it routes through the
Gateway API and reads its metrics from the Prometheus that [kube-prometheus-stack](kube-prometheus-stack.md) runs.

--8<-- "build/chart-docs/flagger/facts.md"

## How it's mirrored

- **Gateway API routing.** Discovery sets `meshProvider` to `gatewayapi:v1`, so Flagger manages `HTTPRoute` resources.
  The Gateway API CRDs and a gateway controller have to be in the cluster already; this chart installs neither.
- **No bundled Prometheus.** `prometheus.install` is off and `metricsServer` points at the kube-prometheus-stack service
  in the `monitoring` namespace. The chart's own `docker.io/prom/prometheus` image is never mirrored, and the manifest
  has no provenance rule for it, so turning it on fails validation.
- **Images move with the chart.** The controller image is tagged with the chart's `appVersion`, so there are no track
  rules.
- **Fully keyless upstream.** The chart and image are both signed by the `fluxcd/flagger` release workflow.

```yaml title="charts/flagger/values/discovery.yaml"
--8<-- "charts/flagger/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/flagger/images.md"

## Accepted findings

--8<-- "build/chart-docs/flagger/allowlist.md"

## Manifest

??? example "charts/flagger/manifest.yaml"

    ```yaml
    --8<-- "charts/flagger/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/flagger/values.md"
