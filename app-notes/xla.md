<!-- oe-app-note:auto:98aa813/24.03-lts-sp4 -->
## 自动沉淀：98aa813 / 24.03-lts-sp4

XLA 根目录 configure.py 是指向 build_tools/configure/configure.py 的符号链接；新版本在 Linux CPU 后端默认启用 hermetic 工具链（Clang 18），configure 阶段无需安装 clang，gcc 依赖可保留。完整 git clone 约 90s（浅克隆可优化但未采用以保持原结构）。镜像为开发环境，仅预配置不实际编译。
<!-- /oe-app-note:auto -->
