<!-- oe-app-note:auto:0.12.2/24.03-lts-sp4 -->
## 自动沉淀：0.12.2 / 24.03-lts-sp4

- jax 0.12.2 的 Python 要求提升到 >=3.12，且 jaxlib 0.12.2 仅提供 cp312+ manylinux_2_27 wheel；openEuler 24.03-lts-sp4 dnf 仓库（OS/everything/EPOL/update）只有 python3.11，因此必须继续从源码构建 Python 3.12.x。
- jax 0.12.2 依赖 jaxlib>=0.12.2,<=0.12.2，Dockerfile 中应固定 jaxlib==${VERSION}，避免与旧版 jaxlib 混用。
- jaxlib cp312 manylinux_2_27 在 x86_64/aarch64 均有官方 wheel，两个架构可由同一 Dockerfile 直接 pip 安装；运行阶段只需复制 /usr/local/python3.12 并重新 ldconfig。
<!-- /oe-app-note:auto -->
