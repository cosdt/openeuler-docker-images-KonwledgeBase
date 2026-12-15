<!-- oe-app-note:auto:26.1.2/24.03-lts-sp4 -->
## 自动沉淀：26.1.2 / 24.03-lts-sp4

Tinker v26.1.2 的 cmake/CMakeLists.txt 用普通 set() 写死 CMAKE_Fortran_FLAGS_RELEASE="-Ofast -march=native"，命令行 -DCMAKE_Fortran_FLAGS_RELEASE 会被普通变量遮蔽而无效；要移除 -march=native 必须改用非 RELEASE 的构建类型（如 CMAKE_BUILD_TYPE=None）并显式传入 CMAKE_Fortran_FLAGS，否则 aarch64/x86_64 镜像会绑定构建机微架构。
<!-- /oe-app-note:auto -->
