<!-- oe-app-note:auto:5.0.2/24.03-lts-sp4 -->
## 自动沉淀：5.0.2 / 24.03-lts-sp4

- 上游 5.0.2 仅修复 bug，构建系统仍要求 CMake>=3.27.6、Boost 1.83.0（mpi+serialization），CMake 选项未变；openEuler 自带 python3-Cython 3.0.8 满足 5.0.2 放宽后的 >=3.0.4,<4.0.0。
- 本 runner 访问 pypi.tuna.tsinghua.edu.cn 返回 HTTP 403，pip 安装会报 “from versions: none”；改用 https://pypi.org/simple 可稳定安装 numpy 1.26.4 / scipy 1.12.0。
- boost 源码编译 + ESPResSo Release 编译（16 核）约 100s 的 ESPResSo 阶段，整体可接受；运行时需保留 /opt/boost/lib 与 /usr/lib64/openmpi/lib 的 LD_LIBRARY_PATH。
<!-- /oe-app-note:auto -->
