<!-- oe-app-note:auto:44e6746/24.03-lts-sp4 -->
## 自动沉淀：44e6746 / 24.03-lts-sp4

构建 boost 1.85（Conan 从源码构建）需要头文件 quadmath.h，openEuler 上需在 dnf 依赖中加入 `libquadmath-devel`。容器内清华 PyPI 镜像可能返回 HTTP 403，`pip install conan` 建议直接用默认索引。x86_64 上 `make release` 在当前 runner 约需 60 分钟以上，Conan 依赖与 bolt 本体均从源码编译通过。
<!-- /oe-app-note:auto -->
