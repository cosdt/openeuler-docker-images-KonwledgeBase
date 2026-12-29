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

opencode 2.6.x CLI `--version` prints `opencode v<version>`; functional tests should strip optional `opencode ` and `v` prefixes before exact comparison. Also `opencode serve` on 2.6.x requires `OPENCODE_SERVER_PASSWORD` and basic auth (`-u opencode:<password>`) with session API at `/api/session`; default Docker bridge DNS may be unavailable in some runners, so local build verification can use `--network host`.
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:2.7.0/24.03-lts-sp4 -->
## 自动沉淀：2.7.0 / 24.03-lts-sp4

2.7.0 上游仓库根目录已无 Dockerfile，官方 Dockerfile 位于 packages/cli/Dockerfile，采用 CI 预编译二进制；openEuler 镜像应直接使用 GitHub release 的 glibc 变体 opencode-linux-{x64-baseline,arm64}.tar.gz，无需 Bun 源码构建。release 包根目录为单个 opencode 二进制（约 262MB），双架构均可用。
<!-- /oe-app-note:auto -->
