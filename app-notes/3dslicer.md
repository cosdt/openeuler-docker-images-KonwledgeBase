<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

- CTK 内置 PythonQt 的 wrapper 生成器会读取环境变量 `PYTHONQT_INCLUDE`（`PythonQt/generator/main.cpp`），用其自带的简单预处理器展开 Qt 头文件。未设置时无法解析 `<bits/wordsize.h>` 的 `__WORDSIZE`，会静默输出 0 个类，随后在 PythonQt configure 处以 `missing generated wrapper sources for Qt 5.15` 失败。Dockerfile 必须保留 `ENV PYTHONQT_INCLUDE=/usr/include`。
- 手动用 `docker exec` 逐条重放 `RUN` 时，`ENV` 不会跨 exec 持久化；必须把 `ENV` 与该 `RUN` 放在同一个 shell 里导出（或检查该变量在生成器运行前已存在），否则会误判构建失败。
- 本机 16 核/30GiB 上完整 Slicer 5.12.4 superbuild 约 2.5 小时：`build-Slicer.sh` 按 8GiB/任务只开 3 并行，VTK 单独用 `-j2`；CI 超时预算需据此设置。VTK、DCMTK、ITK、CTK/PythonQt、内层 Slicer 依次构建，VTK 阶段是最易 OOM 的部分。
<!-- /oe-app-note:auto -->
