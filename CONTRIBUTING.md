# Contributing

**English** · [简体中文](CONTRIBUTING.zh-CN.md)

Applies to strata-silica repositories that have no CONTRIBUTING file of their own.

1. **Start with an Issue or Discussion.** Describe the problem and a verifiable outcome. Questions and ideas go to [Discussions](https://github.com/strata-silica/storage-gitops/discussions); agreed work gets an Issue.
2. **One concern per pull request.** Branch from `main`, sign your commits, follow the repository's PR template and attach evidence (test output, workflow run links or digests).
3. **Change desired state only through pull requests.** Do not edit clusters by hand, move tags or rebuild published artifacts. See the [GitOps apply flow](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.md).
4. **Keep sensitive content out.** Credentials, kubeconfig, decrypted SOPS, runner tokens, customer data, internal endpoints and raw logs never belong in Git, Issues, Discussions or the Wiki.
5. **Report security issues privately** as described in [SECURITY.md](SECURITY.md).
