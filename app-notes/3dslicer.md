<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

3D Slicer SuperBuild 体量大，Release 优化编译在 CI 超时窗口内难以完成；使用 CMAKE_BUILD_TYPE=None 加 -O0 -DNDEBUG，并将 VTK 目标也按内存推导的 PARALLEL_JOBS 并行（约 2 GiB/job）可显著缩短构建时间，且不影响版本/CLI 功能测试。
<!-- /oe-app-note:auto -->
