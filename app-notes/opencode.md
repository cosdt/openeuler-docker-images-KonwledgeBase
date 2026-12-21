<!-- oe-app-note:auto:2.5.1/24.03-lts-sp4 -->
## 自动沉淀：2.5.1 / 24.03-lts-sp4

opencode 1.x 之后 npm 包名迁移为 @opencode/cli-<platform>（安装脚本亦下载 @opencode/cli-linux-x64/arm64），但 GitHub release 直接提供 opencode-linux-{x64,x64-baseline,arm64}[-musl].tar.gz，容器安装最简方式为下载对应 tarball 解压到 /usr/local/bin；x86_64 优先用 baseline 变体兼容无 AVX2 主机，二进制仅依赖基础 glibc，无需 nodejs/npm。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.6.0/24.03-lts-sp4 -->
## 自动沉淀：2.6.0 / 24.03-lts-sp4

2.6.0 起 npm 上已不存在 opencode-ai@<version>（registry 返回 version not found），必须使用 GitHub release 的 opencode-linux-<arch>[-baseline].tar.gz；tarball 根目录即单个 opencode 二进制，直接解压到 /usr/local/bin。上游官方 Dockerfile 仅需 libgcc/libstdc++ 运行时，openEuler 24.03-lts-sp4 基础镜像已自带 curl、tar、ca-certificates、libstdc++，无需 nodejs/npm。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.6.3/24.03-lts-sp4 -->
## 自动沉淀：2.6.3 / 24.03-lts-sp4

2.6.3 仍使用 GitHub release 预编译 tarball，产物名保持 opencode-linux-{x64-baseline,arm64}.tar.gz，解压后为单二进制；openEuler 基础镜像安装 ca-certificates/curl/tar/gzip 即可，无需 nodejs/npm，且不要使用 dnf update。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.6.4/24.03-lts-sp4 -->
## 自动沉淀：2.6.4 / 24.03-lts-sp4

opencode 2.6.x 在 openEuler 上应使用 GitHub release 的 glibc 版 tarball（opencode-linux-x64-baseline.tar.gz / opencode-linux-arm64.tar.gz），不要使用上游 Alpine Dockerfile 对应的 -musl 变体；两个 tarball 根目录均为单个 opencode 二进制，解压到 /usr/local/bin 即可，二进制仅依赖 glibc。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.6.6/24.03-lts-sp4 -->
## 自动沉淀：2.6.6 / 24.03-lts-sp4

opencode 2.6.6 的 `--version` 输出格式为 `opencode v<version>`（带 "opencode v" 前缀），功能测试比较版本时需先剥离该前缀再做精确匹配。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.6.7/24.03-lts-sp4 -->
## 自动沉淀：2.6.7 / 24.03-lts-sp4

当 GitHub Release 尚未发布目标 tag 制品时，可从固定 tag 源码构建：下载 Bun 1.4.4 对应架构压缩包，执行 `bun install --frozen-lockfile --ignore-scripts`，运行 `bun run --cwd packages/core fix-node-pty`，再在 `packages/cli` 下以 `OPENCODE_CHANNEL=latest OPENCODE_VERSION=<version> OPENCODE_TARGET=linux-x64-baseline|linux-arm64 bun run build -- --skip-web-ui --skip-install` 编译；产物路径为 `dist/cli-<target>/bin/opencode`。完整无缓存容器构建约 1 分钟，二进制仅依赖基础镜像已有 glibc。
<!-- /oe-app-note:auto -->
