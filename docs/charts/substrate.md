---
description: "The Agent Substrate control plane: its API server, controllers, identity provider and actor network."
---

# substrate

[Agent Substrate](https://github.com/kagent-dev/substrate) runs agents as sandboxed, snapshotting actors, and kagent
runs every agent on it. This chart installs the control plane in `ate-system`: the API server, the controller, the
identity provider that issues actor JWTs, the credential provider, and the agentgateway-based router and egress proxy.
It's installed by the flux-manifests component for ktiro's agent runtime.

--8<-- "build/chart-docs/substrate/facts.md"

## How it's mirrored

- **The control plane, without atelet.** The platform installs atelet with [substrate-atelet](substrate-atelet.md), so
  discovery sets `atelet.enabled: false` as the runtime does.
- **Third-party images pinned by digest.** The chart pins RustFS (the bundled snapshot store), the AWS CLI (its bucket
  initializer Job) and agentgateway (the actor router and egress proxy) by tag and digest. The component images are
  pinned to the chart's `appVersion`. There are no track rules.
- **The snapshot store.** The bundled RustFS is mirrored as the default. The chart can use an external store instead:
  with `rustfs.enabled: false`, atelet's `objectStore.backend` and `ateApi.snapshotLocation` point at S3 or GCS, and GCS
  needs `objectStorePlugin.transferServiceAccount` for the Google service account that transfers snapshots.
- **PostgreSQL is external.** The chart never deploys a database; it reads the connection Secrets it names.
- **Provenance.** The agentgateway image is keyless-signed. Substrate's charts and images, RustFS and the AWS CLI are
  published unsigned, which is a documented gap.
- **Not mirrored: the gVisor runtime.** The chart's `gvisor-default` SandboxConfig has atelet fetch gVisor release
  tarballs from the public `gs://gvisor` bucket, pinned by sha256. They are not images, so the chart mirror doesn't
  carry them.

```yaml title="charts/substrate/values/discovery.yaml"
--8<-- "charts/substrate/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/substrate/images.md"

## Accepted findings

--8<-- "build/chart-docs/substrate/allowlist.md"

## Manifest

??? example "charts/substrate/manifest.yaml"

    ```yaml
    --8<-- "charts/substrate/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/substrate/values.md"
