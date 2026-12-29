<!-- oe-app-note:auto:44e6746/24.03-lts-sp4 -->
## 自动沉淀：44e6746 / 24.03-lts-sp4

Bolt 的 `make release`/`make export_release` 会在 /root/.conan2 留下约 18GB 源码与构建缓存（含 llvm 包 2.3GB bin）。在同一个 RUN 末尾清理 `/root/.conan2/p/*/s`、`/root/.conan2/p/b/*/b`、`/root/.conan2/p/b/llvm-*/p/bin`、`conan-center-index`，并删除 `/workspace/bolt/_build` 中除 `*/bolt/version/version.h` 外的全部文件后，镜像可缩到约 2.7GB，且 `conan install --build=never --no-remote` 与功能测试仍通过；清理必须与构建处于同一 RUN 才能缩小导出层，避免 aarch64 构建在镜像导出阶段超时。
<!-- /oe-app-note:auto -->
