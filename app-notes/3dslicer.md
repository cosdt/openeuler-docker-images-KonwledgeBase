<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

Slicer v5.12.4 源码默认要求 Python 3.12.10，但 openEuler 24.03-LTS-SP4 的 dnf 仓库仅有 python3 3.11.6；按运行时包策略改用系统 Python 时需同时传入 -DSlicer_USE_SYSTEM_python=ON 和 -DSlicer_REQUIRED_PYTHON_VERSION=3.11.6，并预装 Slicer SuperBuild 在 system-python 模式下检查的 Python 模块（含 nose、packaging、pyparsing、pydicom、highdicom、PIL、dicomweb_client、requests 及其 chardet 依赖等）；上游 cmake 变量名是小写 python。
<!-- /oe-app-note:auto -->
