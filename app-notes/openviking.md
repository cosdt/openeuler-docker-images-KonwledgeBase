<!-- oe-app-note:auto:0.5.9/24.03-lts-sp4 -->
## 自动沉淀：0.5.9 / 24.03-lts-sp4

openviking 0.5.9 的 PyPI wheel 同时提供 manylinux_2_31 x86_64/aarch64 版本，适配 openEuler 24.03 glibc 2.38 与 Python 3.11。镜像需通过 dnf 安装 cairo（libcairo.so.2），否则 cairosvg 导入失败；还需在构建期把全部 tree-sitter-language-pack 语法下载到 OPENVIKING_TREE_SITTER_CACHE_DIR（约 364MB），避免运行期访问 GitHub 下载。pip 安装依赖较多，耗时约 6 分钟。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:0.6.0/24.03-lts-sp4 -->
## 自动沉淀：0.6.0 / 24.03-lts-sp4

0.6.0 上游官方 Dockerfile 改为源码构建（Rust 1.91 + Node 24 + uv），但 PyPI 仍发布 cp310-abi3 manylinux_2_31 的 x86_64/aarch64 wheel，因此可直接 pip 安装；tree-sitter-language-pack 1.13.3 的预热 API 与缓存体积（约 364MB）保持不变，cairosvg 依赖的 cairo 系统包仍需保留。
<!-- /oe-app-note:auto -->
