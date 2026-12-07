# Strata Silica · 云存储

Storage for clusters you own. Bring your own cluster identity, configuration,
signing key and artifact storage. RE8CH consumes the same independent product.

[Install Storage GitOps](https://github.com/strata-silica/storage-gitops/blob/main/docs/standalone-storage.md) · [Components and qualification](https://github.com/strata-silica/storage-gitops/blob/main/docs/component-qualification.md) · [Customer evidence](https://strata-silica.github.io/storage-gitops/#customers)

| Customer | Native receipt | Live usage |
| --- | --- | --- |
| RE8CH | [![RE8CH receipt](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-native.svg)](https://strata-silica.github.io/storage-gitops/#customers) | [![RE8CH usage](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-usage.svg)](https://github.com/strata-silica/storage-gitops/blob/main/customers/USAGE.md) |
| Lumora Lab · qualification | [![Lumora receipt](https://strata-silica.github.io/storage-gitops/customer-status/lumora-lab-native.svg)](https://strata-silica.github.io/storage-gitops/#customers) | [![Lumora usage](https://strata-silica.github.io/storage-gitops/customer-status/lumora-lab-usage.svg)](https://github.com/strata-silica/storage-gitops/blob/main/customers/USAGE.md) |

These are the same validated declarations used by the product repository.
Reporting is opt-in. Native apply is distinct from readiness, functional
acceptance, usage freshness and legacy delivery. Missing/off/stale reporting is
shown explicitly; a collector cannot refresh an old installation success.

Storage GitOps delivers and reconciles pinned components. Rook/Ceph/CSI provide
block, filesystem and object storage; Runtime Anatomy provides storage commits,
diffs, restore and bounded file-access evidence; Harbor/Trivy provide OCI,
vulnerability scans and SBOM. Existing third-party MCP/CLI/API contracts stay
upstream. [Source and releases](https://github.com/strata-silica/storage-gitops).
