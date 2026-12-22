<!-- oe-app-note:auto:5.12.4/24.03-lts-sp4 -->
## 自动沉淀：5.12.4 / 24.03-lts-sp4

3D Slicer v5.12.4（commit 4e21c19d8360242d88d6ca2490bf52400441b8e1）的 SuperBuild 要求 Python 3.12.10（Slicer_REQUIRED_PYTHON_VERSION），并锁定 cp312 的 numpy==2.4.6、scipy==1.17.1 wheel。openEuler 24.03-LTS-SP4 仓库（OS/everything/EPOL）只提供 python3 3.11.6，无 python3.12，因此不能启用 Slicer_USE_SYSTEM_python；这不是可修复的版本对齐项，需保留源码构建 Python。另该版本 SuperBuild 目录不存在 External_Qt.cmake，Qt 5.15 始终通过 find_package 使用系统包，显式设置 Slicer_USE_SYSTEM_QT=ON 即可。
<!-- /oe-app-note:auto -->
