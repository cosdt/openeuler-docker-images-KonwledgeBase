<!-- oe-app-note:auto:3.7.5/24.03-lts-sp4 -->
## 自动沉淀：3.7.5 / 24.03-lts-sp4

etcd 官方 release 产物名使用 Go 架构命名 etcd-v${VERSION}-linux-${TARGETARCH}.tar.gz，Docker 的 TARGETARCH（amd64/arm64）可直接拼接；distroless-static 基础镜像包含 /bin/sh，可执行 harness 注入的 dnf 缓存清理 RUN。
<!-- /oe-app-note:auto -->
