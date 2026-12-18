<!-- oe-app-note:auto:4.2.1/24.03-lts-sp4 -->
## 自动沉淀：4.2.1 / 24.03-lts-sp4

OpenHPC 是元发行版：`ohpc-release-4-1` 只标识 4.x 系列，`/etc/ohpc-release` 为 `OpenHPC release 4 (openEuler_24.03)`，OpenHPC.repo 的 baseurl 为 `http://repos.openhpc.community/OpenHPC/4/openEuler_24.03`；4.2.1 对应 `OpenHPC/4/update.4.2.1` 仓库，当前 `ohpc-base`/`lmod-ohpc` 包版本分别为 `4.2.0-421.ohpc.1.1`/`9.4.5-420.ohpc.12.2`（aarch64/x86_64 均有）。因此测试不能按 `4.2.1` 字面匹配 RPM 版本，也不要用 `ARG VERSION` 推断实际包版本；OpenHPC/4 仓库会随系列更新，严格复现需锁定包 NEVRA。
<!-- /oe-app-note:auto -->
