<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

- Slicer v5.12.4 的 SuperBuild 明确固定 oneTBB `v2022.3.0`（External_tbb.cmake）与 CTKAppLauncher `0.1.34`（External_CTKAPPLAUNCHER.cmake）；外部克隆 TBB/AppLauncher 的脚本应固定到这两个版本，否则默认分支漂移会导致固定 Slicer 版本构建失败。
- Slicer v5.12.4 要求 Python 3.12.10（External_python.cmake 的 `Slicer_REQUIRED_PYTHON_VERSION`）；openEuler 24.03 仓库 python3 为 3.11，无法满足该版本约束，因此 superbuild 源码构建 Python 3.12 属必要，不违反“运行时优先 dnf”的例外条款。
- 该应用缺少 tests/test.sh，后续验证阶段需补充对 `./Slicer` 版本与无头启动的冒烟断言。
<!-- /oe-app-note:auto -->
