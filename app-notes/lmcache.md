<!-- oe-app-note:auto:0.5.9/24.03-lts-sp4 -->
## 自动沉淀：0.5.9 / 24.03-lts-sp4

LMCache 0.5.9 在 setup.py 的 build_py 阶段生成 gRPC 绑定，需要预先安装 grpcio-tools（grpcio==1.78.0、grpcio-tools==1.78.0 已满足）。requirements/common.txt 对 Python<3.14 固定 numpy<=2.2.6，会覆盖基础镜像中的 numpy 2.5.x，属上游约束。GitHub v0.5.9-xpu release 仅提供 Intel XPU wheel，Ascend 镜像应继续从 PyPI sdist 源码构建。csrc/lmcache_native/cache_flush.cpp 已用 __x86_64__ 守卫 x86 专用指令并提供非 x86 回退，aarch64 编译无需源码补丁。
<!-- /oe-app-note:auto -->

<!-- oe-app-note:auto:0.6.0/24.03-lts-sp4 -->
## 自动沉淀：0.6.0 / 24.03-lts-sp4

LMCache 0.6.0 将 Ascend MP 内核移入主仓库（csrc/ascend，经 CMake 构建为 lmcache.npu_ops 与 libcache_kernels.so）。构建时必须去掉 NO_GPU_EXT=1（该变量会让 resolve_profile 返回 None，跳过包括 Ascend 在内的所有 profile），改为 BUILD_WITH_ASCEND=1，并在无 NPU 驱动的构建机设置 SOC_VERSION=Ascend910B3；基础镜像已自带 cmake 3.27.9 与 CANN 9.1.0，无需额外 dnf 包。0.6.0 的 common C++ 扩展会编译 lmcache_native/lmcache_redis/lmcache_fs，requirements/common.txt 会安装 transformers>=5.4、huggingface_hub>=1.5.0 并按上游约束将 numpy 降到 <=2.2.6。
<!-- /oe-app-note:auto -->
