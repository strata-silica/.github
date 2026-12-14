# Strata Silica · 硅基层-云存储

Storage for clusters you own. Bring your own cluster identity, configuration,
signing key and artifact storage. RE8CH consumes the same independent product.

面向自有 Kubernetes 集群的独立存储产品：Rook/Ceph 提供块、文件和对象存储，Harbor/Trivy 托管 OCI 镜像并给出漏洞扫描与 SBOM，Rclone CSI 连接外部存储，Runtime Anatomy 记录存储提交、差异与恢复证据。客户自带集群身份、配置、签名密钥和制品仓库。

[Install Storage GitOps](https://github.com/strata-silica/storage-gitops/blob/main/docs/standalone-storage.md) · [GitOps apply 流程](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.zh.md) · [Components and qualification](https://github.com/strata-silica/storage-gitops/blob/main/docs/component-qualification.md) · [Customer evidence](https://strata-silica.github.io/storage-gitops/#customers)

## 从这里开始 · Start here

| 我想… · I want to… | 入口 · Go to |
| --- | --- |
| 下载并安装 · Download and install | [Latest release](https://github.com/strata-silica/storage-gitops/releases/latest) · [Install and recovery checks](https://github.com/strata-silica/storage-gitops/blob/main/docs/runtime-images.md) |
| 了解变更如何到达集群 · See how changes reach a cluster | [GitOps apply (中文)](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.zh.md) · [English](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.md) |
| 查 API · Browse the API | [Scalar reference](https://strata-silica.github.io/storage-gitops/api-reference/) · [storagectl](https://github.com/strata-silica/storage-gitops/blob/main/docs/storage-api.md) |
| 校验制品来源 · Verify provenance | [Attestations](https://github.com/strata-silica/storage-gitops/attestations) · [GHCR packages](https://github.com/orgs/strata-silica/packages) |
| 提问或交流 · Ask or discuss | [Discussions](https://github.com/strata-silica/storage-gitops/discussions) |
| 看运行记录 · Read operating history | [Wiki](https://github.com/strata-silica/storage-gitops/wiki) |
| 报告安全问题 · Report a vulnerability | [Security policy](https://github.com/strata-silica/.github/blob/main/SECURITY.md) |

## 客户部署 · Customer deployments

| Customer | Native receipt | Live usage |
| --- | --- | --- |
| RE8CH | [![RE8CH receipt](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-native.svg)](https://strata-silica.github.io/storage-gitops/#customers) | [![RE8CH usage](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-usage.svg)](https://github.com/strata-silica/storage-gitops/blob/main/customers/USAGE.md) |
| Lumora Lab · qualification | [![Lumora receipt](https://strata-silica.github.io/storage-gitops/customer-status/lumora-lab-native.svg)](https://strata-silica.github.io/storage-gitops/#customers) | [![Lumora usage](https://strata-silica.github.io/storage-gitops/customer-status/lumora-lab-usage.svg)](https://github.com/strata-silica/storage-gitops/blob/main/customers/USAGE.md) |

These are the same validated declarations used by the product repository.
Reporting is opt-in. Native apply is distinct from readiness, functional
acceptance, usage freshness and legacy delivery. Missing/off/stale reporting is
shown explicitly; a collector cannot refresh an old installation success.

安装回执、运行就绪、功能验收和用量上报是四层独立证据，彼此不能替代；缺失或过期的上报会如实显示。

## 原则 · Principles

- **Git 是期望状态，Kubernetes 是运行状态。** 每个资源只有一个写入者，集群写入只经过受保护的 Environment 与有界 SSA executor。
- **制品一次构建、按 digest 复用。** tag 不可变，发布前验证 attestation 并做隔离冷启动恢复。
- **证据如实分层。** 已部署、已就绪、已实测分开记录，失败与成功同样保留。
- **上游契约保持上游。** 第三方 MCP/CLI/API 不做私有改写。

[Source and releases](https://github.com/strata-silica/storage-gitops)
