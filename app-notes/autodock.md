<!-- oe-app-note:auto:1.2.7/24.03-lts-sp4 -->
## 自动沉淀：1.2.7 / 24.03-lts-sp4

sp4 Dockerfile 用 `make ... C_PLATFORM=-pthread` 覆盖 Makefile 默认 `-static -pthread`，不 sed，`git describe --tags` 干净返回 v1.2.7，`vina --version` 首行为 `AutoDock Vina v1.2.7`；tests/test.sh 顶部关于 `-mod` 的注释只对应 sp3 的 sed 流程，在 sp4 属无害分支。Python 绑定构建依赖 boost-devel/swig，setup.py 的 locate_boost 会命中 /usr/include 与 /usr/lib64（双架构）。
<!-- /oe-app-note:auto -->
