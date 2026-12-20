# 硅基层-云存储 · Strata Silica

[English](README.md) · **简体中文**

面向自有 Kubernetes 集群的独立存储产品。客户自带集群身份、配置、签名密钥和制品仓库。RE8CH 使用的也是同一个独立产品。

Rook/Ceph 提供块、文件和对象存储。Harbor/Trivy 托管 OCI 镜像，并提供漏洞扫描与 SBOM。Rclone CSI 连接外部存储。Runtime Anatomy 记录存储提交、差异、恢复和受限的文件访问证据。

[产品官网](https://stsil.com/zh-CN/) · [安装 Storage GitOps](https://github.com/strata-silica/storage-gitops/blob/main/docs/standalone-storage.md) · [GitOps apply 流程](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.zh.md) · [组件与资格](https://github.com/strata-silica/storage-gitops/blob/main/docs/component-qualification.md) · [客户证据](https://strata-silica.github.io/storage-gitops/#customers)

## 从这里开始

| 我想… | 入口 |
| --- | --- |
| 下载并安装 | [最新版本](https://github.com/strata-silica/storage-gitops/releases/latest) · [安装和恢复验证](https://github.com/strata-silica/storage-gitops/blob/main/docs/runtime-images.md) |
| 了解变更如何到达集群 | [GitOps apply 流程](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.zh.md) |
| 查 API | [Scalar 参考](https://strata-silica.github.io/storage-gitops/api-reference/) · [storagectl](https://github.com/strata-silica/storage-gitops/blob/main/docs/storage-api.md) |
| 管理 Harbor 项目、成员和机器人账号 | [`storagectl harbor`](https://github.com/strata-silica/storage-gitops/blob/main/docs/infrastructure-interfaces.md#harbor-runtime-administration)（英文） |
| 在浏览器里试用存储 | [存储控制台](https://stsil.com/console/) · [RE8CH 入口](https://stsil.com/re8ch) |
| 校验制品来源 | [Attestations](https://github.com/strata-silica/storage-gitops/attestations) · [GHCR 制品](https://github.com/orgs/strata-silica/packages) |
| 提问或交流 | [Discussions](https://github.com/orgs/strata-silica/discussions) |
| 看运行记录 | [Wiki](https://github.com/strata-silica/storage-gitops/wiki) |
| 报告安全问题 | [安全策略](https://github.com/strata-silica/.github/blob/main/SECURITY.zh-CN.md) |

## 客户部署

| 客户 | 原生安装回执 | 实时用量 |
| --- | --- | --- |
| RE8CH | [![RE8CH 回执](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-native.svg)](https://strata-silica.github.io/storage-gitops/#customers) | [![RE8CH 用量](https://strata-silica.github.io/storage-gitops/customer-status/re8ch-usage.svg)](https://github.com/strata-silica/storage-gitops/blob/main/customers/USAGE.md) |

这里只列真实客户，数据与产品仓库使用同一份经过校验的声明。资格验证环境保留在[证据页](https://strata-silica.github.io/storage-gitops/#customers)。上报由客户自愿开启。原生安装、运行就绪、功能验收、用量新鲜度和旧交付路径分别记录，互不替代。缺失、关闭或过期的上报会如实显示，采集器不能刷新一次旧的安装成功。

## 原则

- **Git 是期望状态，Kubernetes 是运行状态。** 每个资源只有一个写入者，集群写入只经过受保护的 Environment 与有界 SSA executor。
- **制品一次构建，按 digest 复用。** tag 不可变，发布前验证 attestation，并在隔离环境完成冷启动与恢复。
- **证据如实分层。** 已部署、已就绪、已实测分开记录，失败与成功同样保留。
- **上游契约保持上游。** 第三方 MCP/CLI/API 契约不做私有改写。

[源码与版本](https://github.com/strata-silica/storage-gitops)
