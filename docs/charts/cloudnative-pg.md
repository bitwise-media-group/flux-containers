---
description:
  "The CloudNativePG operator, which runs PostgreSQL clusters in Kubernetes, and the platform's PostgreSQL images."
---

# cloudnative-pg

[CloudNativePG](https://cloudnative-pg.io/) is a Kubernetes operator that runs PostgreSQL: it manages each `Cluster`'s
instances, failover, switchovers and minor upgrades. The platform runs it cluster-wide, so an application declares its
database as a `Cluster` in its own namespace. It's deployed by the flux-manifests
[`cloudnative-pg`](https://github.com/bitwise-media-group/flux-manifests/tree/main/components/cloudnative-pg) component,
which also installs the [plugin-barman-cloud](plugin-barman-cloud.md) chart for backups.

--8<-- "build/chart-docs/cloudnative-pg/facts.md"

## How it's mirrored

- **The operator image moves with the chart.** The chart pins the operator image to its `appVersion`, so there are no
  track rules. The constraint stays in the chart's minor, because each minor ships a new operator minor and its CRDs;
  flux-manifests bounds the chart the same way.
- **The PostgreSQL images are extras.** The operator launches each `Cluster`'s instance pods from the platform's
  `ClusterImageCatalog`, so `helm template` never sees those images. They are listed in `images.extra`, one
  `standard-trixie` image per supported major (15 to 18), copied from upstream's catalog at one build. Their tags are
  build timestamps that never move, so a new build is a change here and in the catalog together.
- **Signed throughout.** The OCI chart is keyless-signed by the cloudnative-pg/charts release workflow, the operator
  image by the cloudnative-pg release workflow and the PostgreSQL images by the postgres-containers build.
- **Discovery matches the platform.** The CRDs come from the chart's templates and the operator is cluster-wide, as the
  component deploys it. Monitoring stays off, since its PodMonitor and dashboard belong to the observability component.

```yaml title="charts/cloudnative-pg/values/discovery.yaml"
--8<-- "charts/cloudnative-pg/values/discovery.yaml"
```

## Images

--8<-- "build/chart-docs/cloudnative-pg/images.md"

## Accepted findings

--8<-- "build/chart-docs/cloudnative-pg/allowlist.md"

## Manifest

??? example "charts/cloudnative-pg/manifest.yaml"

    ```yaml
    --8<-- "charts/cloudnative-pg/manifest.yaml"
    ```

## Values reference

--8<-- "build/chart-docs/cloudnative-pg/values.md"
