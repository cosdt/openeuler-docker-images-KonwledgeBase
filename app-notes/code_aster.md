<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

Code_Aster 使用 waf 构建时不应容忍 `./waf install -p` 失败；安装后应校验 `/usr/local/bin/aster` 可执行并运行 `aster --version`。仓库内 `aarch64.patch` 实际为 `--disable-metis` 通用构建修复与 pkginfo 补充，与架构无关，双架构均需应用。
<!-- /oe-app-note:auto -->
