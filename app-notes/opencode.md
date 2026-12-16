<!-- oe-app-note:auto:2.5.1/24.03-lts-sp4 -->
## 自动沉淀：2.5.1 / 24.03-lts-sp4

opencode 1.x 之后 npm 包名迁移为 @opencode/cli-<platform>（安装脚本亦下载 @opencode/cli-linux-x64/arm64），但 GitHub release 直接提供 opencode-linux-{x64,x64-baseline,arm64}[-musl].tar.gz，容器安装最简方式为下载对应 tarball 解压到 /usr/local/bin；x86_64 优先用 baseline 变体兼容无 AVX2 主机，二进制仅依赖基础 glibc，无需 nodejs/npm。
<!-- /oe-app-note:auto -->
