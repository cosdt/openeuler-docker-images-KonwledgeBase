<!-- oe-app-note:auto:4.5.0/24.03-lts-sp4 -->
## 自动沉淀：4.5.0 / 24.03-lts-sp4

kata-containers 4.5.0 的 Go 最低版本由 versions.yaml 与 src/runtime/go.mod 共同约束为 1.26.12，升级时需同步调整 Dockerfile 的 GO_VERSION；amd64/arm64 默认使用静态、无 cgo 构建，构建目标仍为 runtime containerd-shim-v2 monitor，现有依赖 curl/make/git/gcc 足够，无需额外源码补丁。
<!-- /oe-app-note:auto -->
