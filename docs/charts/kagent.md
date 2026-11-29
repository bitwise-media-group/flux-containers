---
description: "The kagent controller, UI and built-in tools, which run AI agents on Agent Substrate."
---

# kagent

[kagent](https://kagent.dev/) runs AI agents on Kubernetes. Its controller turns each Agent into Substrate actors, and
the chart also installs the UI, the built-in tool server and a gVisor WorkerPool. It's installed by the flux-manifests
component for ktiro's agent runtime.

--8<-- "build/chart-docs/kagent/facts.md"

## How it's mirrored

- **Runtime images are extras.** The controller launches each agent's Harness runtime from its ConfigMap, digest-pinned,
  so `helm template` never sees those images. The kagent, Claude and Codex runtimes are listed in `images.extra` at
  their `1.0.1` tags, which resolve to exactly the digests the chart packages. So is the gVisor worker image of the
  WorkerPool `kagent-default`, which Substrate launches.
- **No skills image.** kagent 1.0 mounts each skill as the agent's own digest-pinned OCI artifact, so there is no shared
  skills image to mirror.
- **Unsigned chart and images.** kagent and Substrate publish them unsigned on ghcr.io, which is a documented gap.
- **Discovery matches the platform.** No model providers, so no default ModelConfig or key Secret; the WorkerPool on
  gVisor workers; sessions that survive a 48-hour idle suspend; and PostgreSQL external, through the connection Secrets
  the chart names. kagent's development PostgreSQL comes from its CLI, not this chart, so it isn't mirrored.
- **Lockstep with the CRDs** (`kagent`), within the 1.0 minor.

```yaml title="charts/kagent/values/discovery.yaml"
--8<-- "charts/kagent/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/kagent/images.md"

## Accepted findings

--8<-- "build/chart-docs/kagent/allowlist.md"

## Manifest

??? example "charts/kagent/manifest.yaml"

    ```yaml
    --8<-- "charts/kagent/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/kagent/values.md"
