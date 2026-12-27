<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

code_aster 在 24.03-lts-sp4 上若 dnf 提供 python2 但不是 Python 2.7.18，tests/test.sh 的 test_python27 会失败，需在 Dockerfile 中校验版本并回退源码编译 2.7.18。aarch64.patch 新增的 bibpyt/pkginfo.py 将 parentid 写死为 commit，Dockerfile 不应把该值当作上游构建产物断言。
<!-- /oe-app-note:auto -->
