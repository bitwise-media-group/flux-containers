---
description: "The Agent Substrate CRDs: actors, worker pools, sandbox configs and their policies."
---

# substrate-crds

[Agent Substrate](https://github.com/kagent-dev/substrate) runs agents as sandboxed, snapshotting actors. This chart
installs its CRDs; [substrate-podcert](substrate-podcert.md), [substrate-atelet](substrate-atelet.md) and
[substrate](substrate.md) install the rest. It's installed by the flux-manifests component for ktiro's agent runtime.

--8<-- "build/chart-docs/substrate-crds/facts.md"

## How it's mirrored

- **CRDs only.** The chart renders no workloads, so the entry has no images (`images.allowEmpty`).
- **Lockstep with the other Substrate charts.** All four share one version stream, so the `substrate` lockstep group
  bumps them in one pull request. The constraint stays in the 1.0 minor, because kagent and Substrate must be upgraded
  together.
- **Unsigned chart.** Substrate publishes its charts unsigned, which is a documented gap.

```yaml title="charts/substrate-crds/values/discovery.yaml"
--8<-- "charts/substrate-crds/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/substrate-crds/images.md"

## Accepted findings

--8<-- "build/chart-docs/substrate-crds/allowlist.md"

## Manifest

??? example "charts/substrate-crds/manifest.yaml"

    ```yaml
    --8<-- "charts/substrate-crds/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/substrate-crds/values.md"
