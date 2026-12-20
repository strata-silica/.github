# Strata Silica

**English** · [简体中文](https://github.com/strata-silica/.github/blob/main/profile/README.zh-CN.md)

Storage for clusters you own. Bring your own cluster identity, configuration,
signing key and artifact storage. RE8CH consumes the same independent product.

Rook/Ceph provide block, filesystem and object storage. Harbor/Trivy host OCI
images with vulnerability scans and SBOM. Rclone CSI connects external storage.
Runtime Anatomy records storage commits, diffs, restore and bounded file-access evidence.

[Website](https://stsil.com/en/) · [Install Storage GitOps](https://github.com/strata-silica/storage-gitops/blob/main/docs/standalone-storage.md) · [GitOps apply](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.md) · [Components and qualification](https://github.com/strata-silica/storage-gitops/blob/main/docs/component-qualification.md) · [Customer evidence](https://strata-silica.github.io/storage-gitops/#customers)

## Start here

| I want to… | Go to |
| --- | --- |
| Download and install | [Latest release](https://github.com/strata-silica/storage-gitops/releases/latest) · [Install and recovery checks](https://github.com/strata-silica/storage-gitops/blob/main/docs/runtime-images.md) |
| See how changes reach a cluster | [GitOps apply flow](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.md) |
| Browse the API | [Scalar reference](https://strata-silica.github.io/storage-gitops/api-reference/) · [storagectl](https://github.com/strata-silica/storage-gitops/blob/main/docs/storage-api.md) |
| Manage Harbor projects, members and robots | [`storagectl harbor`](https://github.com/strata-silica/storage-gitops/blob/main/docs/infrastructure-interfaces.md#harbor-runtime-administration) |
| Try storage in the browser | [Storage console](https://stsil.com/console/) · [RE8CH entry](https://stsil.com/re8ch) |
| Verify provenance | [Attestations](https://github.com/strata-silica/storage-gitops/attestations) · [GHCR packages](https://github.com/orgs/strata-silica/packages) |
| Ask or discuss | [Discussions](https://github.com/orgs/strata-silica/discussions) |
| Read operating history | [Wiki](https://github.com/strata-silica/storage-gitops/wiki) |
| Report a vulnerability | [Security policy](https://github.com/strata-silica/.github/blob/main/SECURITY.md) |

## Customer deployments

| Customer | Native receipt | Live usage |
| --- | --- | --- |
| RE8CH | [![RE8CH receipt](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-native.svg)](https://strata-silica.github.io/storage-gitops/#customers) | [![RE8CH usage](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-usage.svg)](https://github.com/strata-silica/storage-gitops/blob/main/customers/USAGE.md) |

Only customers are listed, using the same validated declarations used by the product repository. Qualification environments stay on the [evidence page](https://strata-silica.github.io/storage-gitops/#customers).
Reporting is opt-in. Native apply is distinct from readiness, functional
acceptance, usage freshness and legacy delivery. Missing/off/stale reporting is
shown explicitly; a collector cannot refresh an old installation success.

## Principles

- **Git holds desired state; Kubernetes holds runtime state.** Each resource has one writer, and cluster writes go only through protected Environments and the bounded SSA executor.
- **Build once, reuse by digest.** Tags are immutable. Releases verify attestations and pass an isolated cold install and recovery first.
- **Evidence stays layered.** Deployed, ready and functionally tested are recorded separately, and failures are kept alongside successes.
- **Upstream contracts stay upstream.** Third-party MCP/CLI/API contracts are not privately rewritten.

[Source and releases](https://github.com/strata-silica/storage-gitops)
