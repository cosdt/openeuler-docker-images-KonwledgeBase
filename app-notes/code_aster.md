<!-- oe-app-note:auto:832565d/24.03-lts-sp4 -->
## 自动沉淀：832565d / 24.03-lts-sp4

- code_aster 24.03-lts-sp4 的 Python 2 运行时与 numpy 可直接通过 dnf 安装 python2/python2-devel/python2-pip/python2-numpy，无需源码编译 Python 或访问 bootstrap.pypa.io。
- doc/image-info.yml 的 usage 内嵌 `python2 -c` 命令若保留 `\"` 转义，在 YAML 块标量中会原样传入 shell 导致 Python 语法错误，应写成普通双引号。
<!-- /oe-app-note:auto -->
