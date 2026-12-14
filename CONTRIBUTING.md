# Contributing · 贡献指南

适用于 strata-silica 组织下未自带 CONTRIBUTING 的仓库。

1. **先开 Issue 或 Discussion。** 说明要解决的问题和可验证的结果。问题与想法发在 [Discussions](https://github.com/strata-silica/storage-gitops/discussions)，确认要做的工作开 Issue。
2. **一个 PR 一件事。** 从 `main` 新建分支，提交需签名，PR 描述按仓库模板填写并附验证证据（测试输出、workflow run 链接或 digest）。
3. **期望状态只走 PR。** 不手动修改集群、不移动 tag、不重建已发布制品。集群变更如何生效见 [GitOps apply 流程](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.zh.md)。
4. **不提交敏感内容。** 凭据、kubeconfig、解密后的 SOPS、runner token、客户数据、内部地址和原始日志都不能进入 Git、Issue、Discussion 或 Wiki。
5. **安全问题私下报告**，见 [SECURITY.md](SECURITY.md)。

Open an Issue or Discussion first, keep one concern per signed PR with evidence attached, change desired state only through PRs, and never commit secrets or raw logs.
