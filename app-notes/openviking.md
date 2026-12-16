<!-- oe-app-note:auto:0.5.9/24.03-lts-sp4 -->
## 自动沉淀：0.5.9 / 24.03-lts-sp4

openviking 0.5.9 的 PyPI wheel 同时提供 manylinux_2_31 x86_64/aarch64 版本，适配 openEuler 24.03 glibc 2.38 与 Python 3.11。镜像需通过 dnf 安装 cairo（libcairo.so.2），否则 cairosvg 导入失败；还需在构建期把全部 tree-sitter-language-pack 语法下载到 OPENVIKING_TREE_SITTER_CACHE_DIR（约 364MB），避免运行期访问 GitHub 下载。pip 安装依赖较多，耗时约 6 分钟。
<!-- /oe-app-note:auto -->
