<!-- oe-app-note:auto:3.14.2/24.03-lts-sp4 -->
## 自动沉淀：3.14.2 / 24.03-lts-sp4

## oneDNN 构建经验

- 上游仓库不附带 Dockerfile，按 README 的标准 CMake 流程构建即可；CPU-only 默认构建仅需 openEuler 仓库自带的 `gcc gcc-c++ make cmake wget`，无需额外依赖。
- CMake 选项同时接受 `ONEDNN_*` 与旧 `DNNL_*` 前缀；`ONEDNN_BUILD_EXAMPLES=OFF`/`ONEDNN_BUILD_TESTS=OFF` 在 3.13/3.14 均有效，可继续沿用。
- 32 核 x86_64 上完整 `cmake --build` 约 4-5 分钟；安装产物为 `/usr/local/lib/libdnnl.so*`、`/usr/local/include`、`/usr/local/share/doc/dnnl`。
- 陷阱：上游 `v3.14.2` tag 的 `CMakeLists.txt` 仍写 `PROJECT_VERSION 3.14.1`，`ONEDNN_VERBOSE=1` 会打印 `oneDNN v3.14.1`；这是该固定 tag 的真实状态，不要为对齐 tag 名去改版本串或伪造输出。
- aarch64 使用默认 `AARCH64_USE_ACL=OFF` + OpenMP CPU 构建即可，与 x86_64 同源，无需 ARM 源码补丁。
<!-- /oe-app-note:auto -->
