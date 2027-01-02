---
description: "The Barman Cloud plugin for CloudNativePG: WAL archiving and base backups to an object store."
---

# plugin-barman-cloud

The [Barman Cloud plugin](https://cloudnative-pg.io/plugin-barman-cloud/) is a CNPG-I plugin for
[cloudnative-pg](cloudnative-pg.md). It archives WAL and takes base backups to an object store, replacing the operator's
built-in `barmanObjectStore`, which was deprecated in 1.26. An application points its `Cluster` at an `ObjectStore`
through `spec.plugins`. It's deployed by the flux-manifests
[`cloudnative-pg`](https://github.com/bitwise-media-group/flux-manifests/tree/main/components/cloudnative-pg) component,
beside the operator in `cnpg-system`.

--8<-- "build/chart-docs/plugin-barman-cloud/facts.md"

## How it's mirrored

- **Two images, both with the chart.** The chart pins the plugin image and the sidecar the plugin injects into each
  instance pod to its `appVersion`, so there are no track rules. The sidecar is named only in the plugin's ConfigMap,
  which `helm template` can't read as an image, so it is listed in `images.extra`. Each plugin minor can raise the
  operator version it requires, so check that against the [cloudnative-pg](cloudnative-pg.md) entry when reviewing a
  bump.
- **Signed chart, unsigned images.** The OCI chart is keyless-signed by the cloudnative-pg/charts release workflow. Both
  images are published unsigned on ghcr.io, with no cosign signature, bundle or attestation, which is a documented gap.
- **Discovery is the chart's defaults.** The CRDs come from the chart's templates, as the component deploys them.

```yaml title="charts/plugin-barman-cloud/values/discovery.yaml"
--8<-- "charts/plugin-barman-cloud/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/plugin-barman-cloud/images.md"

## Accepted findings

--8<-- "build/chart-docs/plugin-barman-cloud/allowlist.md"

## Manifest

??? example "charts/plugin-barman-cloud/manifest.yaml"

    ```yaml
    --8<-- "charts/plugin-barman-cloud/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/plugin-barman-cloud/values.md"
