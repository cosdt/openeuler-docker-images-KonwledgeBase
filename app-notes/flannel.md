<!-- oe-app-note:auto:0.29.0/24.03-lts-sp4 -->
## 自动沉淀：0.29.0 / 24.03-lts-sp4

flannel 0.29.0 的 go.mod 要求 go 1.26.12（0.28.11 为 1.26.8），需同步更新 GO_VERSION；上游仍仅在 amd64 开启 CGO 并依赖 gcc，arm64 用 CGO_ENABLED=0 可直接构建，无需源码 patch。Dockerfile 中 `dnf remove -y gcc curl` 因 curl 关联受保护包 dnf 会报错，但被 `|| true` 忽略且不影响产物。
<!-- /oe-app-note:auto -->
