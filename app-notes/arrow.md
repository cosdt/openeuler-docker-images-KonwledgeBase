<!-- oe-app-note:auto:27.0.0/24.03-lts-sp4 -->
## 自动沉淀：27.0.0 / 24.03-lts-sp4

Arrow 27.0.0 要求 CMake >= 3.25，公共 C++ 头文件要求 C++20（使用 std::span/std::bit_width），下游编译或功能探针需加 -std=c++20（旧 test.sh 的 -std=c++17 会编译失败）。openEuler 24.03-LTS-SP4 自带 cmake 3.31、gcc 12.3，原默认 `cmake ..` 最小构建未新增任何 dnf 依赖，完整构建约 90 秒；上游 maint-27.0.0 分支存在且指向 27.0.0 发布提交。
<!-- /oe-app-note:auto -->
