---
description: "Agent Substrate's certificate controller, which issues the pod certificates Substrate's mTLS runs on."
---

# substrate-podcert

[Agent Substrate](https://github.com/kagent-dev/substrate) authenticates its components, kagent and PostgreSQL with pod
certificates. This chart installs the controller that issues them; one serves the whole cluster, in
`podcertificate-controller-system`. Its CA pools are created before it is installed. It's installed by the
flux-manifests component for ktiro's agent runtime.

--8<-- "build/chart-docs/substrate-podcert/facts.md"

## How it's mirrored

- **One image, with the chart.** The controller image is pinned to the chart's `appVersion`, so there are no track
  rules.
- **Unsigned chart and image.** Substrate publishes both unsigned on ghcr.io, which is a documented gap.
- **Lockstep with the other Substrate charts** (`substrate`), within the 1.0 minor.

```yaml title="charts/substrate-podcert/values/discovery.yaml"
--8<-- "charts/substrate-podcert/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/substrate-podcert/images.md"

## Accepted findings

--8<-- "build/chart-docs/substrate-podcert/allowlist.md"

## Manifest

??? example "charts/substrate-podcert/manifest.yaml"

    ```yaml
    --8<-- "charts/substrate-podcert/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/substrate-podcert/values.md"
