---
description: "Agent Substrate's node agent, which runs and snapshots actors on each worker node."
---

# substrate-atelet

atelet is [Agent Substrate](https://github.com/kagent-dev/substrate)'s node agent: a DaemonSet that runs actors in their
sandboxes and moves their snapshots to and from the object store. It's installed as its own release before
[substrate](substrate.md), which sets `atelet.enabled: false`, so atelet can be upgraded first as Substrate's version
skew policy requires. It's installed by the flux-manifests component for ktiro's agent runtime.

--8<-- "build/chart-docs/substrate-atelet/facts.md"

## How it's mirrored

- **Two images, both with the chart.** atelet and its object-store plugin sidecar are pinned to the chart's
  `appVersion`, so there are no track rules.
- **Unsigned chart and images.** Substrate publishes them unsigned on ghcr.io, which is a documented gap.
- **Discovery matches the platform.** Snapshots go to the substrate release's bundled RustFS, and the preview gates
  match that release's.
- **Lockstep with the other Substrate charts** (`substrate`), within the 1.0 minor.

```yaml title="charts/substrate-atelet/values/discovery.yaml"
--8<-- "charts/substrate-atelet/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/substrate-atelet/images.md"

## Accepted findings

--8<-- "build/chart-docs/substrate-atelet/allowlist.md"

## Manifest

??? example "charts/substrate-atelet/manifest.yaml"

    ```yaml
    --8<-- "charts/substrate-atelet/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/substrate-atelet/values.md"
