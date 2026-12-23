<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

openEuler 24.03-lts-sp4 上 tests/test.sh 要求 python2 精确为 Python 2.7.18；Dockerfile 先尝试 dnf 安装 python2/python2-devel，仓库缺失或版本不匹配时再源码构建，查询日志位于 /var/log/code_aster-python2-dnf-query.log。
<!-- /oe-app-note:auto -->
