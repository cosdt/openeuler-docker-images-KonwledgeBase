<!-- oe-app-note:auto:1.2.7/24.03-lts-sp4 -->
## 自动沉淀：1.2.7 / 24.03-lts-sp4

确认上游 v1.2.7 的 src/main/main.cpp 在解析参数前无条件打印 "AutoDock Vina "+VERSION，因此 `vina --version` 首行即为版本行，测试的解析方式成立。sp4 Dockerfile 用 `make ... C_PLATFORM=-pthread` 覆盖 Makefile 内置的 `-static -pthread` 且不 sed 修改文件，checkout 保持干净，`git describe --tags` 返回 v1.2.7，test.sh 中针对 sp3 sed 流程的 -mod 归一化在 sp4 下为无害分支。Python 绑定构建依赖同一套 yum 包（boost-devel、swig、python3-numpy、python3-setuptools、python3-packaging），setup.py 的 locate_boost 覆盖 /usr/include 与 /usr/lib64，openEuler 双架构可用。
<!-- /oe-app-note:auto -->
