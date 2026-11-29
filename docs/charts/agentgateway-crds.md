---
description: "The agentgateway CRDs: the resource types the agentgateway controller serves."
---

# agentgateway-crds

[agentgateway](https://agentgateway.dev/) is a proxy for agent, MCP and LLM traffic, configured through the Kubernetes
Gateway API. This chart installs its CRDs, and [agentgateway](agentgateway.md) installs the controller. It's installed
by the flux-manifests component for ktiro's agent runtime. The Gateway API CRDs themselves are not mirrored: GKE
installs and manages its own.

--8<-- "build/chart-docs/agentgateway-crds/facts.md"

## How it's mirrored

- **CRDs only.** The chart renders no workloads, so the entry has no images (`images.allowEmpty`).
- **Lockstep with the controller.** Both charts share one version stream, so the `agentgateway` lockstep group bumps
  them in one pull request. The constraint stays in the 1.7 minor, because agentgateway ships breaking changes every
  minor and bounds the Gateway API versions it supports.
- **Unsigned chart.** The OCI chart at `cr.agentgateway.dev` carries no cosign signature, which is a documented gap.

```yaml title="charts/agentgateway-crds/values/discovery.yaml"
--8<-- "charts/agentgateway-crds/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/agentgateway-crds/images.md"

## Accepted findings

--8<-- "build/chart-docs/agentgateway-crds/allowlist.md"

## Manifest

??? example "charts/agentgateway-crds/manifest.yaml"

    ```yaml
    --8<-- "charts/agentgateway-crds/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/agentgateway-crds/values.md"
