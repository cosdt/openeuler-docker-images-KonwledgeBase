<!-- oe-app-note:auto:0.5.9/24.03-lts-sp4 -->
## 自动沉淀：0.5.9 / 24.03-lts-sp4

LMCache 0.5.9 在 setup.py 的 build_py 阶段生成 gRPC 绑定，需要预先安装 grpcio-tools（grpcio==1.78.0、grpcio-tools==1.78.0 已满足）。requirements/common.txt 对 Python<3.14 固定 numpy<=2.2.6，会覆盖基础镜像中的 numpy 2.5.x，属上游约束。GitHub v0.5.9-xpu release 仅提供 Intel XPU wheel，Ascend 镜像应继续从 PyPI sdist 源码构建。csrc/lmcache_native/cache_flush.cpp 已用 __x86_64__ 守卫 x86 专用指令并提供非 x86 回退，aarch64 编译无需源码补丁。
<!-- /oe-app-note:auto -->
