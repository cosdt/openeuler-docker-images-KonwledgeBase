<!-- oe-app-note:auto:1.16.0/24.03-lts-sp4 -->
## 自动沉淀：1.16.0 / 24.03-lts-sp4

## shiny 升级构建经验

- openEuler 24.03-LTS-SP4 仓库中的 `R` 仅为 4.0.5，而 shiny 1.16.0 依赖 `promises (>= 1.5.0)`，当前 CRAN promises 要求 `R (>= 4.1.0)`，因此 dnf 的 R 无法满足运行需求，仍需源码构建 R 4.4.3。
- shiny 1.16.0 新增 `otel`、`watcher`、`cachem >= 1.1.0`、`promises >= 1.5.0` 等 Imports；`remotes::install_local(..., upgrade = "never")` 会自动拉取并编译（watcher 自带 fswatch，需要 gcc-c++/make）。
- 保留旧 Dockerfile 对 R 4.4.3 `configure` 的 libcurl 兼容 `sed`，否则 openEuler 的 libcurl 8.x 会触发 R configure 退出。
- 参考构建耗时（x86_64，32 核）：builder 依赖安装约 132s，R 4.4.3 编译安装约 183s，shiny 及依赖安装约 233s。最终镜像运行 `tests/test.sh` 通过。
<!-- /oe-app-note:auto -->
