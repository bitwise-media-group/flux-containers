---
description: "The kagent CRDs: agents, harnesses, model configs and tool servers."
---

# kagent-crds

[kagent](https://kagent.dev/) runs AI agents on Kubernetes, on [Agent Substrate](substrate.md). This chart installs its
CRDs, and [kagent](kagent.md) installs the controller. It's installed by the flux-manifests component for ktiro's agent
runtime.

--8<-- "build/chart-docs/kagent-crds/facts.md"

## How it's mirrored

- **CRDs only.** The chart renders no workloads, so the entry has no images (`images.allowEmpty`).
- **Lockstep with the controller.** Both charts share one version stream, so the `kagent` lockstep group bumps them in
  one pull request. The constraint stays in the 1.0 minor, because kagent and Substrate must be upgraded together.
- **Unsigned chart.** kagent publishes its charts unsigned, which is a documented gap.

```yaml title="charts/kagent-crds/values/discovery.yaml"
--8<-- "charts/kagent-crds/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/kagent-crds/images.md"

## Accepted findings

--8<-- "build/chart-docs/kagent-crds/allowlist.md"

## Manifest

??? example "charts/kagent-crds/manifest.yaml"

    ```yaml
    --8<-- "charts/kagent-crds/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/kagent-crds/values.md"
