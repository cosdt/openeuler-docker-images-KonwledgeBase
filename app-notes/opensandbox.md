<!-- oe-app-note:auto:1.3.2/24.03-lts-sp4 -->
## 自动沉淀：1.3.2 / 24.03-lts-sp4

上游 release-1.3.2 的 server/Dockerfile 与 1.3.1 完全一致，无需新增构建步骤；server 使用 hatchling+hatch-vcs，构建时继续用 SETUPTOOLS_SCM_PRETEND_VERSION 注入版本。config.toml 中 sidecar 镜像标签需随版本升级，且 1.3.2 起 allowed_host_paths=[] 表示拒绝所有 host bind mount（非“允许全部”）。
<!-- /oe-app-note:auto -->
