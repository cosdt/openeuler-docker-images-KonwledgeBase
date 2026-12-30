<!-- oe-app-note:auto:23.3.0/24.03-lts-sp4 -->
## 自动沉淀：23.3.0 / 24.03-lts-sp4

v23.3.0 上游新增 Ewald 测试目标仅在 -DTESTS=ON 时启用；镜像构建保持 -DTESTS=OFF 无需安装 Python/NumPy。源码构建与运行仅依赖 gfortran、CMake、OpenBLAS/LAPACK，x86_64 上 v23.3.0 全流程及 H2O 单点计算验证通过。
<!-- /oe-app-note:auto -->
