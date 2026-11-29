---
description: "The agentgateway controller, which runs an agentgateway proxy for each Gateway."
---

# agentgateway

[agentgateway](https://agentgateway.dev/) is a proxy for agent, MCP and LLM traffic, configured through the Kubernetes
Gateway API. This chart installs the controller, which creates the default GatewayClass `agentgateway` and deploys a
proxy for each Gateway of that class. Its CRDs come from [agentgateway-crds](agentgateway-crds.md). It's installed by
the flux-manifests component for ktiro's agent runtime.

--8<-- "build/chart-docs/agentgateway/facts.md"

## How it's mirrored

- **Two images, both with the chart.** The controller image renders from the chart. The proxy image is deployed by the
  controller for each Gateway, so `helm template` never sees it, and it is listed in `images.extra`. Both are pinned to
  the chart's `appVersion`, so there are no track rules.
- **Signed images, unsigned chart.** Both images are keyless-signed by agentgateway's release workflow. The OCI chart
  carries no cosign signature, which is a documented gap.
- **Lockstep with the CRDs.** The `agentgateway` lockstep group bumps both charts in one pull request, within the 1.7
  minor.

```yaml title="charts/agentgateway/values/discovery.yaml"
--8<-- "charts/agentgateway/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/agentgateway/images.md"

## Accepted findings

--8<-- "build/chart-docs/agentgateway/allowlist.md"

## Manifest

??? example "charts/agentgateway/manifest.yaml"

    ```yaml
    --8<-- "charts/agentgateway/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/agentgateway/values.md"
