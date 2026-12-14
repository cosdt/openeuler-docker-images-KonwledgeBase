<!-- oe-app-note:auto:9.8.0/24.03-lts-sp4 -->
## 自动沉淀：9.8.0 / 24.03-lts-sp4

作为 C++ 库镜像，最终 FROM 阶段必须保留 gcc/gcc-c++/make/cmake 及 openmpi-devel，否则用户无法在容器内编译链接；image-info 的 usage 应与 tests/test.sh 的验证命令（config.h 版本宏、ldd 检查 MPI 链接）保持一致。
<!-- /oe-app-note:auto -->
